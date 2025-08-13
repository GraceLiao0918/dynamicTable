<template>
  <div>
    <!-- Header -->
    <h2>Dynamic Table</h2>
    <div class="flex gap-2" style="margin-bottom: 2vh">
      <el-tag type="primary" size="large" style="margin-right: 1%"
        >动态分页方式</el-tag
      >
      <el-tag type="success" size="large" style="margin-right: 1%"
        >排序，表头旁的两个小三角分别为顺序和倒序排序</el-tag
      >
      <el-tag type="info" size="large" style="margin-right: 1%"
        >过滤，筛选出大于等于输入数值的数据信息</el-tag
      >
      <el-tag type="warning" size="large" style="margin-right: 1%"
        >ID搜索</el-tag
      >
    </div>
    <!-- Main -->
    <div>
      <div style="margin-bottom: 2vh">
        <span>筛选出log2FoldChange大于等于输入数值的数据信息：</span>
        <el-input
          v-model="compareVal"
          style="width: 20%; margin-right: 5%"
          placeholder="Compare for log2FoldChange"
          @input="handleCompare"
          @blur="handleCompareVal"
        ></el-input>
        <span>根据ID搜索：</span>
        <el-input
          v-model="searchID"
          style="width: 20%"
          placeholder="Search by ID"
          @input="handleSearch"
          @blur="handleSearchId"
        ></el-input>
      </div>
      <!-- TableMain -->
      <el-table :data="curTableList" style="width: 100%">
        <el-table-column prop="ID" label="ID" sortable />
        <el-table-column prop="baseMean" label="baseMean" sortable />
        <el-table-column
          prop="log2FoldChange"
          label="log2FoldChange"
          sortable
        />
        <el-table-column prop="lfcSE" label="lfcSE" sortable />
        <el-table-column prop="stat" label="stat" sortable />
        <el-table-column prop="pvalue" label="pvalue" sortable />
        <el-table-column prop="padj" label="padj" sortable />
      </el-table>
      <Pager
        class="page"
        v-if="total > pageSize"
        :total="total"
        @get-currentPage="getCurrentPage"
        @get-pageSize="getPageSize"
      ></Pager>
    </div>
    <!-- Footer -->
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import Pager from "../components/pageTable.vue";

// ront-end-dynamic-table.xlsx 表格数据
// ront-end-dynamic-table.xlsx进行数据转换为json类型
import data from "../assets/front-end-dynamic-table.json";
// 总数据
const tableData = ref([]);

// 数据数量
const total = ref(0);
// 分页数据
const curTableList = ref([]);
// ID搜索
const searchID = ref("");
// log2FoldChange大于等于输入数值
const compareVal = ref(null);

// 分页
const currentPage = ref(1);
const getCurrentPage = (val) => {
  currentPage.value = val;
  if (compareVal.value != null) {
    handleCompare();
  } else {
    init(tableData, tableList);
  }
};
const pageSize = ref(10);
const getPageSize = (val) => {
  pageSize.value = val;
  if (compareVal.value != null) {
    handleCompare();
  } else {
    init(tableData, tableList);
  }
};

const tableList = computed(() => {
  return tableData.value.slice(
    (currentPage.value - 1) * pageSize.value,
    currentPage.value * pageSize.value
  );
});

function init(totalData, curData) {
  tableData.value = data;
  total.value = totalData.value.length;
  curTableList.value = curData.value;
}
init(tableData, tableList);

// ID搜索
function handleSearch() {
  console.log(searchID.value);
  const filterIdList = computed(() => {
    return tableData.value.filter((item) => {
      return item.ID.toString()
        .toLowerCase()
        .includes(searchID.value.trim().toLowerCase());
    });
  });
  console.log(filterIdList.value);
  // curTableList.value = filterIdList.value;
  // total.value = curTableList.value.length;
  init(filterIdList, filterIdList);
}
function handleSearchId() {
  init(tableData, tableList);
}

// 过滤
function handleCompare() {
  const filterCompareList = computed(() => {
    return tableData.value.filter((item) => {
      return (
        typeof item.log2FoldChange == "number" &&
        item.log2FoldChange >= compareVal.value
      );
    });
  });
  const curCompareList = computed(() => {
    return filterCompareList.value.slice(
      (currentPage.value - 1) * pageSize.value,
      currentPage.value * pageSize.value
    );
  });
  init(filterCompareList, curCompareList);
}
function handleCompareVal() {
  if (compareVal.value == null || compareVal.value == 0) {
    init(tableData, tableList);
  }
}
</script>

<style scoped>
span {
  font-family: Inter, "Helvetica Neue", Helvetica, "PingFang SC",
    "Hiragino Sans GB", "Microsoft YaHei", "微软雅黑", Arial, sans-serif;
}
</style>