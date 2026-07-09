---
name: vue2-to-vue3-composition
description: Use when 需要把 Vue2 Options API 的 .vue 单文件组件迁移为 Vue3 Composition API，且要求使用普通 JavaScript、不使用 TypeScript，并将改动范围限制在 .vue 文件内
---

# Vue2 转 Vue3 Composition API

## 概览

将 Vue2 Options API 的 `.vue` 单文件组件迁移为 Vue3 Composition API。默认使用 `<script setup>` 和普通 JavaScript，不添加 `lang="ts"`，不编写 TypeScript 类型、接口、泛型。

迁移时只修改 `.vue` 文件。若必须修改依赖、构建配置、入口文件、路由、状态管理或外部工具函数，先停止并向用户报告。

## 执行流程

1. 先列迁移计划，等待用户批准。
2. 编辑任何 `.vue` 文件前，完整读取该文件。
3. 识别组件中的 `props`、`data`、`computed`、`watch`、`methods`、生命周期、`components`、`mixins`、`filters`、`refs`、`emit`、路由和状态管理用法。
4. 优先复用项目已有组件、封装函数、常量和工具方法，不重新穿透多层调用链实现已有能力。
5. 一次只迁移一个组件，或一小组强相关组件。
6. 迁移完成后展示完整 diff，等待用户确认。
7. 在声明完成前，运行能覆盖本次 `.vue` 改动的最小验证命令，包括项目已有的 lint、类型检查、测试或构建命令。

## 推荐目标结构

优先从 Options API：

```vue
<script>
export default {
  name: 'Demo',
  props: {},
  data() {
    return {}
  },
  computed: {},
  watch: {},
  methods: {},
  mounted() {}
}
</script>
```

迁移为 Composition API：

```vue
<script setup>
import { computed, onMounted, ref, watch } from 'vue'

const props = defineProps({})
const emit = defineEmits([])

const count = ref(0)

const doubled = computed(() => count.value * 2)

function increment() {
  count.value += 1
}

watch(count, (value, oldValue) => {
  // 保持原 watch 行为
})

onMounted(() => {
  // 保持原 mounted 行为
})
</script>
```

## 语法映射

| Vue2 Options API | Vue3 Composition API |
|---|---|
| `data()` | `ref()` / `reactive()` |
| `methods` | 普通函数 |
| `computed` | `computed()` |
| `watch` | `watch()` |
| `created` | `<script setup>` 顶层同步逻辑 |
| `mounted` | `onMounted()` |
| `beforeDestroy` | `onBeforeUnmount()` |
| `destroyed` | `onUnmounted()` |
| `props` | `defineProps()` |
| `$emit` | `defineEmits()` 返回的 `emit` |
| `$refs` | `ref(null)` 模板引用 |
| `$nextTick` | 从 `vue` 导入 `nextTick` |
| `components` | import 后模板直接使用 |
| `filters` | 普通函数或 `computed` |
| `mixins` | 优先迁移为组合逻辑；若需新增 composable，先报告 |

## 常见转换

### data

基础类型使用 `ref`：

```js
const loading = ref(false)
const keyword = ref('')
```

对象状态使用 `reactive`：

```js
const form = reactive({
  name: '',
  age: ''
})
```

脚本中访问 `ref` 使用 `.value`，模板中不需要：

```js
loading.value = true
```

### methods

将 `methods` 内的方法改为顶层函数。所有 `this.xxx` 都替换为对应变量、函数、`props`、`emit` 或导入 API。

```js
function submit() {
  emit('submit', form)
}
```

### computed

```js
const fullName = computed(() => `${form.firstName} ${form.lastName}`)
```

不要直接解构 `reactive` 对象后继续期望响应式；需要解构时使用 `toRefs`。

### watch

Vue2：

```js
watch: {
  keyword: {
    handler(value) {
      this.search(value)
    },
    immediate: true
  }
}
```

Vue3：

```js
watch(
  keyword,
  (value) => {
    search(value)
  },
  { immediate: true }
)
```

监听 `props` 时使用 getter：

```js
watch(
  () => props.id,
  (id) => {
    loadDetail(id)
  },
  { immediate: true }
)
```

### 生命周期

| Vue2 | Vue3 |
|---|---|
| `beforeCreate` / `created` | `<script setup>` 顶层逻辑 |
| `beforeMount` | `onBeforeMount` |
| `mounted` | `onMounted` |
| `beforeUpdate` | `onBeforeUpdate` |
| `updated` | `onUpdated` |
| `beforeDestroy` | `onBeforeUnmount` |
| `destroyed` | `onUnmounted` |
| `activated` | `onActivated` |
| `deactivated` | `onDeactivated` |

### props

使用普通 JS 对象声明，不使用 TypeScript：

```js
const props = defineProps({
  title: {
    type: String,
    default: ''
  },
  visible: {
    type: Boolean,
    default: false
  }
})
```

### emit

```js
const emit = defineEmits(['update:visible', 'submit'])

function close() {
  emit('update:visible', false)
}
```

### refs

Vue2：

```js
this.$refs.form.validate()
```

Vue3：

```js
const formRef = ref(null)

function validate() {
  formRef.value?.validate()
}
```

模板：

```vue
<el-form ref="formRef"></el-form>
```

### router、route、store

若项目已使用 Vue Router 4：

```js
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()
```

若项目已使用 Vuex 4：

```js
import { useStore } from 'vuex'

const store = useStore()
```

如果项目当前依赖不支持这些组合式 API，不要自行修改依赖或配置，先报告。

## 模板注意事项

- `filters` 已移除：`{{ price | money }}` 改为 `{{ formatMoney(price) }}`。
- `.sync` 改为 `v-model:propName`。
- 自定义组件 `v-model` 默认使用 `modelValue` 和 `update:modelValue`。
- `.native` 已移除，需要组件显式透传或声明事件。
- `v-if` 和 `v-for` 不要放在同一元素上；改用 `computed` 过滤列表。
- 旧 `slot` / `slot-scope` 优先改为 `v-slot`。
- `$listeners` 已移除，事件监听合并进 `$attrs`；脚本访问时使用 `useAttrs()`。
- `$scopedSlots` 已移除；脚本访问插槽时使用 `useSlots()`。
- `$children` 已移除，不要依赖子组件实例数组。

## 完整示例

迁移前：

```vue
<template>
  <section>
    <p>{{ message }}</p>
    <p>{{ doubled }}</p>
    <button @click="increment">增加</button>
  </section>
</template>

<script>
export default {
  name: 'CounterPanel',
  props: {
    initialCount: {
      type: Number,
      default: 0
    }
  },
  data() {
    return {
      count: this.initialCount,
      message: ''
    }
  },
  computed: {
    doubled() {
      return this.count * 2
    }
  },
  watch: {
    count(value) {
      this.message = `当前值：${value}`
      this.$emit('change', value)
    }
  },
  methods: {
    increment() {
      this.count += 1
    }
  },
  mounted() {
    this.message = `当前值：${this.count}`
  }
}
</script>
```

迁移后：

```vue
<template>
  <section>
    <p>{{ message }}</p>
    <p>{{ doubled }}</p>
    <button @click="increment">增加</button>
  </section>
</template>

<script setup>
import { computed, onMounted, ref, watch } from 'vue'

const props = defineProps({
  initialCount: {
    type: Number,
    default: 0
  }
})

const emit = defineEmits(['change'])

const count = ref(props.initialCount)
const message = ref('')

const doubled = computed(() => count.value * 2)

function increment() {
  count.value += 1
}

watch(count, (value) => {
  message.value = `当前值：${value}`
  emit('change', value)
})

onMounted(() => {
  message.value = `当前值：${count.value}`
})
</script>
```

## 检查清单

- [ ] 只修改 `.vue` 文件。
- [ ] 没有添加 `lang="ts"`。
- [ ] 没有 TypeScript 类型、接口、泛型。
- [ ] 没有残留不必要的 `this.`。
- [ ] `ref` 在脚本中使用 `.value`。
- [ ] `props` 通过 `defineProps` 声明。
- [ ] 事件通过 `defineEmits` 发出。
- [ ] 生命周期已替换为 Vue3 对应函数。
- [ ] `filters`、`.sync`、`.native`、`$listeners`、`$scopedSlots`、`$children` 已处理或报告。
- [ ] 未新增外部 composable、工具函数、配置文件或依赖。
- [ ] 已运行本次改动范围的最小验证命令。

## 必须停止确认的情况

- 迁移需要修改非 `.vue` 文件。
- 需要升级依赖、修改构建配置或入口文件。
- 复杂 `mixins` 无法安全内联到当前 `.vue`。
- 使用事件总线 `$on`、`$off`、`$once`，且项目没有现成 Vue3 替代封装。
- 组件依赖 `$parent`、`$children` 等未文档化父子实例访问。
- 无法判断旧逻辑意图，或没有项目内先例可参考。
