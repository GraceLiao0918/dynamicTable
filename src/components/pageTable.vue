<template>
  <div class="page">
    <div>共 {{ props.total }} 条</div>
    <div class="select">
      <el-select v-model="pageSize" @change="changeSize($event)">
        <el-option
          v-for="(item, index) in pageSizeArr"
          :key="index"
          :value="item"
          :label="item + ' / Page'"
        />
      </el-select>
    </div>
    <div>
      <button @click="prevPage">上一页</button>
      <button @click="firstPage" v-if="pageStartandEnd.start > 1">1</button>
      <button v-if="pageStartandEnd.start > 2">...</button>
      <button
        v-for="(page, index) in continues"
        :key="index"
        :class="{ active: page + pageStartandEnd.start - 1 === currentPage }"
        @click="clickPage(page + pageStartandEnd.start - 1)"
      >
        {{ page + pageStartandEnd.start - 1 }}
      </button>
      <button v-if="pageStartandEnd.end < pageNum - 1">...</button>
      <button @click="lastPage" v-if="pageStartandEnd.end < pageNum">
        {{ pageNum }}
      </button>
      <button @click="nextPage">下一页</button>
    </div>
    <div>
      <span>前往</span>
      <input
        @change="changePage($event)"
        v-model="currentPage"
        style="width: 30%"
      />
      <span>页</span>
    </div>
  </div>
</template>

<script setup>
import { defineProps, ref, computed, onMounted, defineEmits } from "vue";
//接收父组件传来的数据
const props = defineProps({
  total: Number,
});
//定义pageSize
const pageSize = ref(10);
const pageSizeArr = [10, 20, 50];
//连续页码数
const continues = 5;
//当前页
const currentPage = ref(1);
//总页数
const pageNum = computed(() => {
  return Math.ceil(props.total / pageSize.value);
});
//连续显示的页码
const pageStartandEnd = computed(() => {
  let start = 0; //开始
  let end = 0; //结束
  if (continues >= pageNum.value) {
    //连续页码数大于总页码数
    start = 1;
    end = pageNum.value;
  } else {
    //总页码数大于连续页码数
    start = currentPage.value - Math.floor(continues / 2);
    end = currentPage.value + Math.floor(continues / 2);
    if (start < 1) {
      //开始页码小于1
      start = 1;
      end = continues;
    }
    if (end > pageNum.value) {
      //结束页码大于总页码
      start = pageNum.value - continues + 1;
      end = pageNum.value;
    }
  }
  return { start, end };
});
//向父组件发送当前页码与页码尺寸
const emit = defineEmits(["get-currentPage", "get-pageSize"]); //生成emit方法
const sendCurrentPage = () => {
  emit("get-currentPage", currentPage.value);
};
const sendPageSize = () => {
  emit("get-pageSize", pageSize.value);
};
//上一页按钮
const prevPage = () => {
  if (currentPage.value <= 1) return;
  currentPage.value--;
  sendCurrentPage();
};
//首页按钮
const firstPage = () => {
  currentPage.value = 1;
  sendCurrentPage();
};
//下一页按钮
const nextPage = () => {
  if (currentPage.value >= pageNum.value) return;
  currentPage.value++;
  sendCurrentPage();
};
//尾页按钮
const lastPage = () => {
  currentPage.value = pageNum.value;
  sendCurrentPage();
};
//点击页码按钮
const clickPage = (val) => {
  currentPage.value = val;
  sendCurrentPage();
};
//输入框输入页码
const changePage = (e) => {
  let x = e.target.value;
  if (x < 1 || x > pageNum.value) {
    currentPage.value = 1;
    return;
  }
  currentPage.value = Math.ceil(x); //防止输入小数
  sendCurrentPage();
};
//修改PageSize
const changeSize = () => {
  sendPageSize(); //发送PageSize
  currentPage.value = 1; //页码置为1
  sendCurrentPage();
};
onMounted(() => {
  sendPageSize();
  sendCurrentPage();
});
</script>
 
<style scoped>
.page {
  position: relative;
  left: 36%;
  width: 66%;
  height: 10vh;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: Inter, "Helvetica Neue", Helvetica, "PingFang SC",
    "Hiragino Sans GB", "Microsoft YaHei", "微软雅黑", Arial, sans-serif;
}
.page div {
  font-family: Inter, "Helvetica Neue", Helvetica, "PingFang SC",
    "Hiragino Sans GB", "Microsoft YaHei", "微软雅黑", Arial, sans-serif;
}
.page .select {
  width: 20%;
}
.page button {
  margin: 0 5px;
  background-color: #fff;
  cursor: pointer;
  border: none;
  text-align: center;
  font-family: Inter, "Helvetica Neue", Helvetica, "PingFang SC",
    "Hiragino Sans GB", "Microsoft YaHei", "微软雅黑", Arial, sans-serif;
}
.page input {
  border-radius: 5px;
  height: 3.6vh;
  margin-left: 5px;
  margin-right: 5px;
  text-align: center;
  font-family: Inter, "Helvetica Neue", Helvetica, "PingFang SC",
    "Hiragino Sans GB", "Microsoft YaHei", "微软雅黑", Arial, sans-serif;
  border: 1px solid rgba(128, 128, 128, 0.456);
}
.active {
  color: #409eff;
}
input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  -webkit-appearance: none;
}
</style>