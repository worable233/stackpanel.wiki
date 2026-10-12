# 商品类型与上游关联（Product Type / Upstream）

store 插件是底层容器：商品、购物车、订单、履约调度、服务实例容器，对任何具体商品类型零感知。每个商品类型（云服务器、发卡、会员等）由一个独立插件扩展；外部上游（如智简魔方）通过「上游商品数据源」为商品表单提供可选的上游商品关联。

## 概念

- **商品类型（ProductType）**：`EXTENSION_POINTS.productType`（`store.productType`）。类型插件定义某类型商品的形态：类型展示名、类型配置字段（表单）、后端校验，以及本平台即上游的本地履约（占位/托管交付，不依赖任何外部上游）。
- **上游（Upstream）**：`EXTENSION_POINTS.upstreamProductSource`（`upstream.product.source`）。上游插件提供「可关联的上游商品」（搜索/取单个）。商品可关联也可不关联；关联时同步上游价格到 `product.cost`（成本，仅后台可见），标题/简介/图标默认预填上游信息（可改）。

两个概念正交：类型插件不依赖上游；上游插件不依赖具体类型。

## 商品类型插件

```typescript
import { EXTENSION_POINTS, definePlugin } from '@stackpanel/sdk';
import type {
  FulfillmentProvider,
  ProductConfigField,
  ProductTypeProvider,
  ProvisionContext,
  ProvisionResult,
} from '@stackpanel/sdk';
import { z } from 'zod';

const configFields: ProductConfigField[] = [
  { name: 'region', label: '区域', type: 'select', required: true,
    options: [{ label: '华东', value: 'east-china' }] },
  { name: 'specs.cpu', label: 'CPU（核）', type: 'number', min: 1 },
];

const configSchema = z.object({ region: z.string().min(1), specs: z.object({ cpu: z.number().optional() }).optional() });

// 本平台即上游的本地履约（占位/托管）。
const provider: FulfillmentProvider = {
  id: 'my-type', name: '我的类型（本平台）', fulfillmentTypes: ['my_type'],
  async provision(ctx: ProvisionContext): Promise<ProvisionResult> {
    return { status: 'ACTIVE', providerServiceId: null,
      runtime: { status: 'ACTIVE', ...((ctx.product.metadata ?? {}) as object) } };
  },
};

const productType: ProductTypeProvider = { ...provider, label: '我的类型', configFields, configSchema };

export const plugin = definePlugin({
  manifest: { id: 'store-product-my-type', name: '我的类型', version: '0.1.0', requires: ['store'] },
  onActivate: (ctx) => {
    ctx.registerExtension(EXTENSION_POINTS.productType, productType);
    ctx.registerExtension(EXTENSION_POINTS.fulfillmentProvider, provider);
  },
});
```

- `fulfillmentTypes`：本插件认领的类型 key（写入 `product.fulfillmentType`）。
- `configFields`：管理端商品表单的类型配置字段（数据驱动，store 通用渲染；存到 `product.metadata`）。
- `configSchema`：创建/编辑商品时后端校验类型配置。
- 无上游关联时，store 履约调度回退到该类型插件的本地履约（`providerId` 为空时按 `fulfillmentType` 找类型插件）。

## 上游插件（如 zjmf-upstream）

```typescript
import { EXTENSION_POINTS } from '@stackpanel/sdk';
import type { UpstreamProductItem, UpstreamProductSource } from '@stackpanel/sdk';

const source: UpstreamProductSource = {
  id: 'zjmf', name: '智简魔方',
  async search(query, options) { /* 返回 UpstreamProductItem[] */ },
  async get(id) { /* 返回单个或 null */ },
  async associate({ productId, item }) {
    // 在自己的表里建立 本地商品 ↔ 上游商品 映射（履约时据此定位上游实例）。
  },
  async dissociate(productId) { /* 删除映射 */ },
};

onActivate: (ctx) => ctx.registerExtension(EXTENSION_POINTS.upstreamProductSource, source);
```

`UpstreamProductItem`：`id`（上游商品 id，→ `product.providerProductId`）、`name`、
`price`（分单位，→ `product.cost`）、`description`/`icon`/`specs`（预填默认值）、`sourceRef`（上游实例标识）。

## 商品表单的「关联上游商品」

- 仅当 ≥1 个上游插件激活时，商品表单才显示「关联上游商品（可选）」区块。
- 搜索由 store 代理到上游 source（`GET /store/upstream-products/:provider?q=`）。
- 选择上游商品 → 写入 `providerId` + `providerProductId`、同步 `cost`，标题/简介/图标默认预填（可改）。
- 不选直接创建 → 普通商品（`providerId` 为空，履约走类型插件本地交付）。

## store 通用 API

| 方法 | 路径 | 说明 |
| ---- | ---- | ---- |
| GET | `/store/product-types` | 活跃商品类型（含 configFields） |
| GET | `/store/upstream-sources` | 活跃上游插件 |
| GET | `/store/upstream-products/:provider?q=` | 搜索上游商品 |
| GET | `/store/upstream-products/:provider/:productId` | 取单个上游商品 |

## 示例插件

- `store-product-server`：云服务器（区域/规格/计费周期 + 本平台本地履约）。
- `store-product-card`：发卡/兑换码（`card_codes` 码池 + 付款弹码履约 + 码池管理路由）。
