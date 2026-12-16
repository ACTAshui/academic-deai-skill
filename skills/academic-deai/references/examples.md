# 中英文改写示例

以下数据均为虚构。示例展示如何取舍信息，不提供可套用的研究结论。

## 1　删掉辩解，保留改变判断的条件

**原稿**

需要特别强调的是，本研究并无意声称新方法在所有环境中均具有优势。对于干燥试样，新方法的平均绝对误差由基线的 0.8 mm 降至 0.5 mm。在浸水试样上，两种方法均为 0.9 mm。总体而言，新方法表现出卓越的优越性。

**改稿**

在干燥试样上，新方法将平均绝对误差从 0.8 mm 降至 0.5 mm。浸水后，两种方法的平均绝对误差均为 0.9 mm。

**English**

For dry specimens, the mean absolute error was 0.5 mm with the new method and 0.8 mm with the baseline. After immersion, both methods gave a mean absolute error of 0.9 mm.

最后一句决定了能否将优势推广到浸水条件。保留这组对照，就无需另加一段免责声明。

## 2　同一观察，两种证据强度

**原稿**

随着保温时间由 5 min 延长至 20 min，孔隙率由 8% 降至 5%，充分证明气泡逸出是孔隙减少的根本原因。

**只有孔隙率测量时**

保温时间从 5 min 延长至 20 min 后，孔隙率下降了 3 个百分点，由 8% 降至 5%。

**若另有原位成像，且确实拍到气泡逸出**

保温时间从 5 min 延长至 20 min 后，孔隙率由 8% 降至 5%。原位图像记录到气泡在保温期间从熔体表面逸出，这一过程可能使孔隙率降低。

成像支持这条解释，尚不能量化它对总降幅的贡献。第一种材料不足以写出第二种改稿。

## 3　把图题和分析分开

**原稿**

图 4 不同位置的温度变化表明外层降温较快，中心仍维持较高温度，这充分体现出温度分布的复杂性。（a）表面。（b）中心。两处初温为 80 °C，冷却 60 s 后分别为 42 °C 和 68 °C。

**图题**

图 4 冷却过程中的温度变化。（a）表面。（b）中心。

**正文**

试样表面和中心的初温均为 80 °C。冷却 60 s 后，表面温度降至 42 °C［图 4(a)］，中心温度仍为 68 °C［图 4(b)］，两处相差 26 °C。

只有一个时点的温差时，不据此断言全程冷却速率恒定或反推出材料热导率。

## 4　把操作记录改成可复现的方法

**原稿**

首先将数据输入处理模块，然后调用三点移动平均功能，实现对每条曲线的有效平滑，最后输出处理结果。输出时只保存每条曲线内部各点的平滑值。

**改稿**

对每条曲线作三点移动平均。输出不含首尾两点的平滑值。

若原稿没说窗口是否居中，不要自行写成居中平均。若端点处理的先后次序影响复现，先向作者核实。

## 5　英文结果要读得出谁和谁在比

**Original**

It is worth noting that the proposed approach demonstrated a remarkable improvement in performance. The median runtime for 40 images was 18 s with the baseline and 12 s with the new solver. Both used the same stopping criterion. Three images took longer with the new solver.

**Edited**

With the same stopping criterion, the median runtime across 40 images fell from 18 s with the baseline to 12 s with the new solver. The new solver took longer on three images.

中位数下降不代表每张图都更快。不要把运行时间下降约三分之一改成速度提高三分之一。

## 6　用作者自己的删改判断文风

作者把“由图 2 可以非常直观地看出，随着转速增加，振幅呈现出逐渐增大的变化趋势”改成了“振幅随转速升高而增大［图 2］”。

遇到同一稿件中的“从图 6 可以明显看出，在 30 Hz 附近出现了一个十分明显的峰值”，可改为“响应曲线在 30 Hz 附近出现峰值［图 6］”。保留“附近”。样稿中的转速和振幅不能移到这一句。

## 7　哪些句子可以原样保留

“在 20 °C 下，三组试样的残余变形均小于 0.2 mm。”

对象、条件、范围和结果都清楚。不要改成“研究结果充分表明，试样具有优异的变形恢复能力”。
