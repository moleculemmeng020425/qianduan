<template>
  <PageWrapper contentFullHeight>
    <a-card>
      <UnitSelect @option-selected="handleOptionSelected" />

      <BasicTable @register="optimisticTable">
        <template #action="{ record }">
          <TableAction
            :actions="[
              {
                label: '趋势',
                onClick: handleOpenTrend.bind(null, record),
              },
              {
                label: '分析',
                // 点击打开分析弹窗
                onClick: handleAnalysis.bind(null, record),
              }
            ]"
          />
        </template>
      </BasicTable>
    </a-card>

    <TrendModal @register="registerTrendModal" />
    <AnalysisModal @register="registerAnalysisModal" />
  </PageWrapper>
</template>

<script lang="ts">
  import { defineComponent, ref } from 'vue';
  import { PageWrapper } from '/@/components/Page';
  import UnitSelect from './UnitSelect.vue';
  import { Card } from 'ant-design-vue';
  import { getOptimisticApi } from '/@/api/benchmark/models';

  import { BasicTable, useTable, TableAction } from '/@/components/Table';
  import { BasicColumn } from '/@/components/Table/src/types/table';
  import { useModal } from '/@/components/Modal';

  // 引入弹窗组件
  import TrendModal from './TrendModal.vue';
  import AnalysisModal from './AnalysisModal.vue'; // 【新增】引入分析弹窗

  import dayjs from 'dayjs';

  export default defineComponent({
    name: 'OptimisticIndex',
    components: {
      PageWrapper,
      UnitSelect,
      ACard: Card,
      BasicTable,
      TableAction,
      TrendModal,
      AnalysisModal, // 【新增】注册组件
    },
    setup() {
      const loading = ref<Boolean>(false);
      const selectData = ref(null);
      const systemId = ref(null);
      const search = ref(null);
      const st = ref('');
      const et = ref('');

      // 注册趋势弹窗
      const [registerTrendModal, { openModal: openTrendModal }] = useModal();
      // 【新增】注册分析弹窗
      const [registerAnalysisModal, { openModal: openAnalysisModal }] = useModal();

      const tableSchema: BasicColumn[] = [
        {
          title: '目标参数名称',
          dataIndex: 'targetName',
        },
        {
          title: '边界参数名称',
          dataIndex: 'boundaryName',
        },
        {
          title: '当前目标值',
          dataIndex: 'targetValue',
        },
        {
          title: '当前边界值',
          dataIndex: 'boundaryValue',
        },
        {
          title: '历史最优值',
          dataIndex: 'historyBest',
          width: 150,
        },
      ];

      const [optimisticTable, methods] = useTable({
        columns: tableSchema,
        pagination: true,
        bordered: true,
        canResize: false,
        actionColumn: {
          width: 180,
          title: '操作',
          dataIndex: 'action',
          slots: { customRender: 'action' },
        },
      });

      const handleOptionSelected = (values) => {
        console.log(values);
        selectData.value = values;
        systemId.value = values['system'];
        search.value = values['name'];
        const [startDate, endDate] = values['time'];
        const startDateDate = startDate.toDate();
        const endDateDate = endDate.toDate();
        st.value = dayjs(startDateDate).format('YYYY-MM-DD HH:mm:ss');
        et.value = dayjs(endDateDate).format('YYYY-MM-DD HH:mm:ss');
        getOptimistic();
      };

      async function getOptimistic() {
        const params = {
          id: systemId.value,
          search: search.value,
          st: st.value,
          et: et.value,
        };
        console.log(params);
        const result = await getOptimisticApi(params);
        methods.setTableData(result);
      }

      // 打开趋势图弹窗
      function handleOpenTrend(record) {
        openTrendModal(true, {
      id: record.id,
      record: record,
      st: st.value,
      et: et.value
  });
}

      // 【新增】打开分析弹窗
      function handleAnalysis(record) {
        openAnalysisModal(true, {
          record: record, // 将包含 analysisData 的整行数据传给弹窗
        });
      }

      return {
        loading,
        handleOptionSelected,
        selectData,
        systemId,
        optimisticTable,
        // 返回给模板使用
        registerTrendModal,
        registerAnalysisModal, // 【新增】
        handleOpenTrend,
        handleAnalysis
      };
    },
  });
</script>
