<template>
  <BasicModal
    v-bind="$attrs"
    @register="registerModal"
    title="历史最优值趋势分析"
    width="900px"
    :footer="null"
  >
    <div class="p-4">
      <div class="mb-4 flex items-center justify-between">
        <div class="font-bold text-lg">{{ targetName }}</div>
        <div class="flex items-center">
          <span class="mr-2">查询时间范围:</span>
          <a-range-picker
            show-time
            v-model:value="dateRange"
            format="YYYY-MM-DD HH:mm:ss"
            :allowClear="false"
          />
          <a-button type="primary" class="ml-2" :loading="loading" @click="handleQuery">
            查询
          </a-button>
        </div>
      </div>

      <div ref="chartRef" style="width: 100%; height: 450px;"></div>
    </div>
  </BasicModal>
</template>

<script lang="ts">
  import { defineComponent, ref, nextTick } from 'vue';
  import { BasicModal, useModalInner } from '/@/components/Modal';
  import { DatePicker, Button, message } from 'ant-design-vue';
  import * as echarts from 'echarts';
  import dayjs, { Dayjs } from 'dayjs'; // 引入 Dayjs 类型

  // 确保 models.ts 修改保存后，这里就不会飘红了
  import { getHistoryTrendApi } from '/@/api/benchmark/model/models';

  export default defineComponent({
    name: 'TrendModal',
    components: { BasicModal, ARangePicker: DatePicker.RangePicker, AButton: Button },
    setup() {
      const chartRef = ref<HTMLDivElement | null>(null);
      const loading = ref(false);

      // 【修改 1：修复类型报错】
      // 定义为 [Dayjs, Dayjs] 元组，或者 undefined
      const dateRange = ref<[Dayjs, Dayjs]>();

      const targetName = ref('');
      let currentSystemId: number | null = null;
      let chartInstance: echarts.ECharts | null = null;

           const [registerModal, { setModalProps }] = useModalInner(async (data) => {
        console.log('1. 弹窗已打开，接收到数据:', data); // 【调试日志】

        loading.value = true;
        setModalProps({ confirmLoading: false });

        currentSystemId = data.id;
        const record = data.record;
        targetName.value = record.targetName;

        // 初始化时间
        if (data.st && data.et) {
            dateRange.value = [dayjs(data.st), dayjs(data.et)];
        } else {
            dateRange.value = [dayjs().subtract(1, 'day'), dayjs()];
        }

        await nextTick();
        initChart();

        console.log('2. 准备发起后端请求...'); // 发起请求
        handleQuery();
        // ===========================================
      });


      function initChart() {
        if (!chartRef.value) return;
        if (chartInstance) chartInstance.dispose();
        chartInstance = echarts.init(chartRef.value);
        // ... setOption 初始化配置 (保持你原有的即可) ...
      }

      function updateChart(bestData: any[], actualData: any[]) {
        if (!chartInstance) return;

        let xData: string[] = [];
        // 获取 X 轴时间数据
        if (bestData && bestData.length > 0) {
             xData = bestData.map((item: any) => item.time);
        } else if (actualData && actualData.length > 0) {
             xData = actualData.map((item: any) => item.time);
        }

        const bestSeriesData = bestData ? bestData.map((item: any) => [item.time, item.value]) : [];
        const actualSeriesData = actualData ? actualData.map((item: any) => [item.time, item.value]) : [];

        chartInstance.setOption({
          tooltip: {
            trigger: 'axis'
          },
          legend: {
            data: ['历史最优值', '历史值'], // 图例顺序
            top: '2%'
          },
          xAxis: {
            type: 'category',
            data: xData,
            boundaryGap: false
          },
          yAxis: {
            type: 'value',
            scale: true
          },
          series: [
            {
              name: '历史最优值',     // 【名字】：历史最优值
              type: 'line',
              smooth: true,
              symbol: 'none',
              data: bestSeriesData,   // 【数据】：bestSeriesData
              itemStyle: {
                color: '#1890ff'     // 【颜色】：蓝色 (Blue)
              }
            },
            {
              name: '历史值',         // 【名字】：历史值
              type: 'line',
              smooth: true,
              symbol: 'none',
              data: actualSeriesData, // 【数据】：actualSeriesData
              itemStyle: {
                color: '#52c41a'     // 【颜色】：绿色 (Green)
              }
            }
          ]
        }, true);
      }

      async function handleQuery() {
        // 检查 dateRange 是否有值
        console.log('3. handleQuery 被调用'); // 【调试日志】
        if (!dateRange.value || dateRange.value.length < 2) {
            message.warning('请选择时间范围');
            return;
        }

        loading.value = true;
        try {
            // dateRange.value[0] 肯定是 Dayjs 对象
            const st = dateRange.value[0].format('YYYY-MM-DD HH:mm:ss');
            const et = dateRange.value[1].format('YYYY-MM-DD HH:mm:ss');
            console.log('4. 发送请求参数:', { id: currentSystemId, st, et });
            const params = { id: currentSystemId, st, et };

            const result = await getHistoryTrendApi(params);
            console.log('5. 后端返回结果:', result); // 【调试日志】
            const trendList = result?.trend_data || [];

            if (trendList.length > 0) {
                // 后端返回 { time, actual_value, optimal_value }
                const bestData = trendList.map((item: any) => ({
                    time: item.time,
                    value: item.optimal_value
                }));
                const actualData = trendList.map((item: any) => ({
                    time: item.time,
                    value: item.actual_value
                }));
                updateChart(bestData, actualData);
            } else {
                message.info('该时间段内无数据');
                updateChart([], []);
            }
        } catch (error) {
            console.error(error);
            updateChart([], []);
        } finally {
            loading.value = false;
        }
      }

      return { registerModal, chartRef, dateRange, loading, handleQuery, targetName };
    },
  });
</script>

