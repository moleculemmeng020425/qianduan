<template>
  <BasicModal
    v-bind="$attrs"
    @register="registerModal"
    title="参数分析"
    width="900px"
    :footer="null"
  >
    <div class="p-4">
      <div class="mb-2 font-bold border-l-4 border-blue-500 pl-2">目标参数</div>
      <a-table
        :columns="targetColumns"
        :dataSource="targetData"
        :pagination="false"
        bordered
        size="small"
        class="mb-6"
      >
        <template #bodyCell="{ column, record }">
          <template v-if="column.dataIndex === 'deviation'">
             <span v-if="typeof record.deviation === 'number'" :class="record.deviation >= 0 ? 'text-red-500' : 'text-green-500'">
              {{ record.deviation > 0 ? '+' : '' }}{{ record.deviation.toFixed(2) }}
            </span>
            <span v-else>{{ record.deviation }}</span>
          </template>
        </template>
      </a-table>

      <div class="mb-2 font-bold border-l-4 border-blue-500 pl-2">边界参数</div>
      <a-table
        :columns="paramColumns"
        :dataSource="boundaryData"
        :pagination="false"
        bordered
        size="small"
        class="mb-6"
      >
        <template #bodyCell="{ column, record }">
           <template v-if="column.dataIndex === 'deviation'">
             <span v-if="typeof record.deviation === 'number'" :class="record.deviation >= 0 ? 'text-red-500' : 'text-green-500'">
              {{ record.deviation > 0 ? '+' : '' }}{{ record.deviation.toFixed(2) }}
            </span>
            <span v-else>{{ record.deviation }}</span>
          </template>
        </template>
      </a-table>

      <div v-if="relatedData && relatedData.length > 0">
        <div class="mb-2 font-bold border-l-4 border-blue-500 pl-2">相关参数</div>
        <a-table
            :columns="paramColumns"
            :dataSource="relatedData"
            :pagination="false"
            bordered
            size="small"
        >
          <template #bodyCell="{ column, record }">
              <template v-if="column.dataIndex === 'deviation'">
              <span v-if="typeof record.deviation === 'number'" :class="record.deviation >= 0 ? 'text-red-500' : 'text-green-500'">
                {{ record.deviation > 0 ? '+' : '' }}{{ record.deviation.toFixed(2) }}
              </span>
              <span v-else>{{ record.deviation }}</span>
            </template>
          </template>
        </a-table>
      </div>

    </div>
  </BasicModal>
</template>

<script lang="ts">
  import { defineComponent, ref } from 'vue';
  import { BasicModal, useModalInner } from '/@/components/Modal';
  import { Table } from 'ant-design-vue';

  export default defineComponent({
    name: 'AnalysisModal',
    components: { BasicModal, ATable: Table },
    setup() {
      const targetData = ref<any[]>([]);
      const boundaryData = ref<any[]>([]);
      const relatedData = ref<any[]>([]);

      // 目标参数列定义
      const targetColumns = [
        { title: '目标参数名称', dataIndex: 'name', align: 'center' },
        { title: '当前值', dataIndex: 'current', align: 'center' },
        { title: '最优值', dataIndex: 'optimal', align: 'center' },
        { title: '偏差值', dataIndex: 'deviation', align: 'center' },
        { title: '单位', dataIndex: 'unit', align: 'center' },
      ] as any;

      // 通用参数列定义
      const paramColumns = [
        { title: '序号', width: 60, align: 'center', customRender: ({index}) => index + 1 },
        { title: '参数名', dataIndex: 'name', align: 'center' },
        { title: '当前值', dataIndex: 'current', align: 'center' },
        { title: '最优值', dataIndex: 'optimal', align: 'center' },
        { title: '偏差值', dataIndex: 'deviation', align: 'center' },
        { title: '单位', dataIndex: 'unit', align: 'center' },
      ] as any;

      const [registerModal] = useModalInner((data) => {
        console.log('分析弹窗接收数据:', data);

        targetData.value = [];
        boundaryData.value = [];
        relatedData.value = [];

        const record = data.record || {};
        // 兼容处理：analysisData 可能是 Map (新) 或 Array (旧)
        const analysis = record.analysisData || {};

        // 1. 处理目标参数
        if (analysis.target) {
            // 新逻辑：后端直接返回了 unit 和 optimal
            const t = analysis.target;
            const currentVal = parseFloat(t.current);
            const optimalVal = parseFloat(t.optimal);
            let dev: number | string = '-';

            if (!isNaN(currentVal) && !isNaN(optimalVal)) {
                dev = currentVal - optimalVal;
            }

            targetData.value = [{
                name: t.name,
                current: t.current,
                optimal: t.optimal,
                deviation: dev,
                unit: t.unit || '' // 显示单位
            }];
        } else {
            // 降级逻辑（防止旧数据报错）
            targetData.value = [{
                name: record.targetName,
                current: record.targetValue,
                optimal: record.historyBest,
                deviation: 0,
                unit: ''
            }];
        }

        // 2. 处理边界参数
        if (analysis.boundary) {
            boundaryData.value = analysis.boundary;
        } else if (Array.isArray(analysis)) {
            // 兼容旧数组格式
            boundaryData.value = analysis;
        }

        // 3. 处理相关参数
        if (analysis.related) {
            relatedData.value = analysis.related;
        }
      });

      return {
        registerModal,
        targetColumns,
        paramColumns,
        targetData,
        boundaryData,
        relatedData
      };
    },
  });
</script>
