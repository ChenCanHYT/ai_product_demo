<script setup>
import { computed, ref } from 'vue'

const activeMenu = ref('orders')
const searchKeyword = ref('')

const rawOrders = ref([
  {
    id: 'SO-202603-001',
    customerName: '华为科技有限公司',
    status: '待发货',
    amount: 12999,
    date: '2026-03-10 09:32',
    channel: '官网',
  },
  {
    id: 'SO-202603-002',
    customerName: '深圳星辰电子',
    status: '已完成',
    amount: 5899,
    date: '2026-03-11 14:20',
    channel: '线下渠道',
  },
  {
    id: 'SO-202603-003',
    customerName: '上海云享信息',
    status: '待付款',
    amount: 2399,
    date: '2026-03-12 10:05',
    channel: '小程序',
  },
  {
    id: 'SO-202603-004',
    customerName: '北京睿智数据',
    status: '已取消',
    amount: 3999,
    date: '2026-03-12 16:18',
    channel: '官网',
  },
  {
    id: 'SO-202603-005',
    customerName: '广州盛世贸易',
    status: '已完成',
    amount: 8999,
    date: '2026-03-13 11:43',
    channel: '经销商',
  },
])

const filteredOrders = computed(() => {
  const keyword = searchKeyword.value.trim().toLowerCase()
  if (!keyword) return rawOrders.value
  return rawOrders.value.filter((order) => {
    return (
      order.id.toLowerCase().includes(keyword) ||
      order.customerName.toLowerCase().includes(keyword) ||
      order.status.toLowerCase().includes(keyword) ||
      order.channel.toLowerCase().includes(keyword)
    )
  })
})

const handleMenuSelect = (index) => {
  activeMenu.value = index
}
</script>

<template>
  <div class="app-root">
    <el-container class="layout">
      <!-- 顶部导航 -->
      <el-header class="header" height="56px">
        <div class="header-left">
          <div class="logo">AI DEMO</div>
          <div class="system-name">订单管理后台</div>
        </div>
        <div class="header-right">
          <el-space alignment="center" :size="16">
            <span class="header-link">帮助中心</span>
            <el-divider direction="vertical" />
            <div class="user-info">
              <el-avatar size="small">A</el-avatar>
              <span class="user-name">Admin</span>
            </div>
          </el-space>
        </div>
      </el-header>

      <el-container>
        <!-- 左侧菜单 -->
        <el-aside class="aside" width="220px">
          <el-menu
            :default-active="activeMenu"
            class="menu"
            @select="handleMenuSelect"
          >
            <el-menu-item index="overview">
              <el-icon>
                <DataLine />
              </el-icon>
              <span>数据总览</span>
            </el-menu-item>
            <el-menu-item index="orders">
              <el-icon>
                <List />
              </el-icon>
              <span>订单管理</span>
            </el-menu-item>
            <el-menu-item index="customers">
              <el-icon>
                <UserFilled />
              </el-icon>
              <span>客户管理</span>
            </el-menu-item>
            <el-menu-item index="settings">
              <el-icon>
                <Setting />
              </el-icon>
              <span>系统设置</span>
            </el-menu-item>
          </el-menu>
        </el-aside>

        <!-- 主内容区 -->
        <el-main class="main">
          <div class="page-header">
            <div>
              <h2 class="page-title">订单列表</h2>
              <p class="page-subtitle">查看和管理最近的业务订单</p>
            </div>
            <div class="page-actions">
              <el-button type="primary">
                <el-icon class="btn-icon">
                  <Plus />
                </el-icon>
                新建订单
              </el-button>
            </div>
          </div>

          <!-- 筛选区 -->
          <el-card class="filter-card" shadow="never">
            <div class="filter-row">
              <el-input
                v-model="searchKeyword"
                placeholder="搜索订单号 / 客户名称 / 状态 / 渠道"
                clearable
                class="filter-search"
              >
                <template #prefix>
                  <el-icon>
                    <Search />
                  </el-icon>
                </template>
              </el-input>
              <div class="filter-buttons">
                <el-button>重置</el-button>
                <el-button type="primary">查询</el-button>
              </div>
            </div>
          </el-card>

          <!-- 表格 -->
          <el-card class="table-card" shadow="never">
            <template #header>
              <div class="table-header">
                <span>订单列表（Mock 数据）</span>
                <span class="table-header-sub">
                  共 {{ filteredOrders.length }} 条记录
                </span>
              </div>
            </template>

            <el-table
              :data="filteredOrders"
              border
              stripe
              class="orders-table"
            >
              <el-table-column
                prop="id"
                label="订单号"
                min-width="160"
                show-overflow-tooltip
              />
              <el-table-column
                prop="customerName"
                label="客户名称"
                min-width="180"
                show-overflow-tooltip
              />
              <el-table-column prop="channel" label="渠道" width="120" />
              <el-table-column prop="amount" label="订单金额（¥）" width="140">
                <template #default="{ row }">
                  <span class="amount">¥ {{ row.amount.toLocaleString() }}</span>
                </template>
              </el-table-column>
              <el-table-column prop="status" label="状态" width="110">
                <template #default="{ row }">
                  <el-tag
                    :type="
                      row.status === '已完成'
                        ? 'success'
                        : row.status === '待发货'
                          ? 'warning'
                          : row.status === '待付款'
                            ? 'info'
                            : 'danger'
                    "
                    size="small"
                  >
                    {{ row.status }}
                  </el-tag>
                </template>
              </el-table-column>
              <el-table-column prop="date" label="创建时间" width="180" />
              <el-table-column label="操作" width="160" fixed="right">
                <template #default>
                  <el-button type="primary" link size="small">详情</el-button>
                  <el-button type="primary" link size="small">编辑</el-button>
                </template>
              </el-table-column>
            </el-table>
          </el-card>
        </el-main>
      </el-container>
    </el-container>
  </div>
</template>

<style scoped>
.app-root {
  height: 100vh;
  background-color: #f5f7fa;
}

.layout {
  height: 100%;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.04);
  background-color: #ffffff;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  background: linear-gradient(135deg, #409eff, #36cfc9);
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: center;
}

.system-name {
  font-size: 16px;
  font-weight: 600;
  color: #303133;
}

.header-right {
  display: flex;
  align-items: center;
}

.header-link {
  font-size: 13px;
  color: #606266;
  cursor: pointer;
}

.header-link:hover {
  color: #409eff;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 8px;
}

.user-name {
  font-size: 13px;
  color: #303133;
}

.aside {
  border-right: 1px solid #ebeef5;
  background-color: #ffffff;
}

.menu {
  border-right: none;
}

.main {
  padding: 16px 20px 20px;
  background-color: #f5f7fa;
}

.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.page-title {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: #303133;
}

.page-subtitle {
  margin: 4px 0 0;
  font-size: 13px;
  color: #909399;
}

.page-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.btn-icon {
  margin-right: 4px;
}

.filter-card {
  margin-bottom: 16px;
}

.filter-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.filter-search {
  flex: 1;
}

.filter-buttons {
  display: flex;
  gap: 8px;
}

.table-card {
  height: calc(100% - 132px);
  display: flex;
  flex-direction: column;
}

.table-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 14px;
}

.table-header-sub {
  color: #909399;
  font-size: 12px;
}

.orders-table {
  width: 100%;
}

.amount {
  font-weight: 500;
  color: #303133;
}

@media (max-width: 960px) {
  .aside {
    display: none;
  }

  .main {
    padding: 12px;
  }

  .page-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }
}
</style>
