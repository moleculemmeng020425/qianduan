<template>
  <BasicModal
    v-bind="$attrs"
    @register="registerModal"
    title="工况数据分析"
    width="1100px"
    :footer="null"
  >
    <BasicTable @register="registerTable" />
  </BasicModal>
</template>

<script lang="ts">
  import { defineComponent } from 'vue';
  import { BasicModal, useModalInner } from '/@/components/Modal';
  import { BasicTable, useTable } from '/@/components/Table';
  import { defHttp } from '/@/utils/http/axios';

  export default defineComponent({
    name: 'TrainAnalysisModal',
    components: { BasicModal, BasicTable },
    setup() {
      // 1. 定义表头
      const columns: any[] = [
        { title: '工况ID', dataIndex: 'bId', width: 120, align: 'center' },
        { title: '开始时间', dataIndex: 'Starttime', width: 160, align: 'center' },
        { title: '结束时间', dataIndex: 'EndTime', width: 160, align: 'center' },
        { title: '样本数', dataIndex: 'SampleNum', width: 80, align: 'center' },
        { title: '目标值', dataIndex: 'TargetValue', width: 100, align: 'center',
          customRender: ({ text }) => text ? Number(text).toFixed(2) : '-' },

        ...Array.from({ length: 10 }, (_, i) => ({
          title: `B${i + 1}`,
          dataIndex: `B${i + 1}`,
          width: 90,
          align: 'center',
          customRender: ({ text }) => text ? Number(text).toFixed(2) : '-',
        })),

        ...Array.from({ length: 6 }, (_, i) => ({
          title: `R${i + 1}`,
          dataIndex: `R${i + 1}`,
          width: 90,
          align: 'center',
          customRender: ({ text }) => text ? Number(text).toFixed(2) : '-'
        })),
      ];

      // 2. 注册表格
      const [registerTable, { setTableData, setLoading }] = useTable({
        columns: columns,
        showIndexColumn: true,
        pagination: false,
        scroll: { y: 500, x: 2000 }, // 开启横向滚动，确保 R 列可见
        bordered: true,
        striped: true,
        size: 'small'
      });

      // 3. 注册弹窗逻辑
      // ... 在 setup 内部的 registerModal 之后
      const [registerModal] = useModalInner(async (data) => {
        setLoading(true);
        try {
          const res = await defHttp.get({
            url: '/model/train/analysis',
            params: { id: data.modelId, st: data.st, et: data.et, type: data.type }
          });
          // 【核心修正】由于后端返回 Result.ok(list)，数据在 result 字段中
          setTableData(res?.result || res);
        } catch (error) {
          console.error("加载详情失败:", error);
          setTableData([]);
        } finally {
          setLoading(false);
        }
      });

      // 【核心修正】必须将定义的 register 变量 return 出去
      return {
        registerModal,
        registerTable
      };
    }, // setup 结束
  });
</script>
