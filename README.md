# 心肌動作電位模擬 Cardiac Action Potential

單一 HTML 檔案的教學模擬器，無外部相依、可離線使用。

## 功能
- Hodgkin–Huxley 風格簡化 ODE 模型（RK4 積分）：I_Na、I_Ca,L、I_K、I_K1、I_f 離子電流與閘門動力學
- 心室肌 0–4 期分期標示、APD50/APD90、dV/dt_max、靜止/峰值電位量測
- 竇房結節律點自發節律與 If 阻斷示意
- 細胞外鉀（低/高血鉀）、Na/Ca/K 通道阻斷滑桿與預設；E_K 由 Nernst 方程計算
- 離子電流軌跡圖；EAD/DAD、折返機制說明與波長 λ = CV × ERP 計算機

## 免責聲明
本站僅供教育用途，非醫療建議，不能用於診斷或治療。所有數值為簡化教學模型示意值。
