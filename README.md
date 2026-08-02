# README

Goals: 使用 UV-based PYTHON 建構能夠切換不同數值方法的全球大氣環流模型。

## Project Management

### 專案管理工作流程 (/[mermaid-expert])

管理流程+規格規劃+開發流程



### 專案管理狀態階層 (npm:pi-soly + npm:pi-subagent)

- Roadmaps
- Milestones
- Phases
- Plans
- Tasks


Superpowers:

## Methodology - Grids 

1. 
2. 
3. 




## APPENDIX: An Example Roadmap for development GCM

project_name: "AeroDyn-Core: 全球與中尺度大氣動力核心及氣候模型"
version: "0.1.0"
start_date: "2026-08-03"

phases:
  - phase_id: "P1"
    phase_name: "基礎架構與全球網格設計"
    description: "建立模型的數學基礎、座標系統與網格離散化。"
    milestones:
      - milestone_id: "M1.1"
        objective: "完成全球網格設計與座標系統建立"
        qualitative_goals: ["全球網格設計", "原始大氣控制方程組"]
        verification_criteria:
          - "實作等經緯度網格 (Lat-Lon) 與 icosahedral 網格（如 HEALPix 或 Yin-Yang）的座標轉換。"
          - "網格面積總和與地球表面積 (4πR²) 的相對誤差 < 1e-10。"
        deliverables: ["grid_generator.py/cpp", "coordinate_transform_module"]

      - milestone_id: "M1.2"
        objective: "原始大氣控制方程組的數學重構"
        qualitative_goals: ["原始大氣控制方程組"]
        verification_criteria:
          - "推導並實作靜力與非靜力平衡下的原始方程組 (Primitive Equations)。"
          - "完成方程組在選定網格上的符號運算驗證 (使用 SymPy 或 Mathematica)。"
        deliverables: ["equations_derivation.pdf", "symbolic_math_verification.ipynb"]

  - phase_id: "P2"
    phase_name: "動力核心數值方法實作與驗證 (Dynamical Core)"
    description: "開發並驗證多種基於物理基礎的數值方法，這是模型的心臟。"
    milestones:
      - milestone_id: "M2.1"
        objective: "有限差分法之蛙跳法 (Leapfrog) 與時間積分"
        qualitative_goals: ["有限差分法之蛙跳法"]
        verification_criteria:
          - "實作 1D/2D 淺水方程組 (SWE) 的蛙跳時間積分。"
          - "解決蛙跳法的計算模式分裂問題 (實作 Robert-Asselin 濾波器)。"
          - "通過 Williamson et al. (1992) 標準測試案例 2 (穩態非線性 Rossby 波)。"
        deliverables: ["leapfrog_solver", "test_case_2_results"]

      - milestone_id: "M2.2"
        objective: "有限差分法之 RK3 (Runge-Kutta 3rd order) 實作"
        qualitative_goals: ["有限差分法之RK3"]
        verification_criteria:
          - "實作 WRF 風格的 RK3 時間積分方案（包含 acoustic time stepping）。"
          - "對比蛙跳法，證明 RK3 在處理高頻聲波時無需額外的時間濾波器，且 L2 誤差收斂率符合 O(Δt³)。"
        deliverables: ["rk3_acoustic_solver", "convergence_study_report"]

      - milestone_id: "M2.3"
        objective: "波譜法 (Spectral Method) 動力核心"
        qualitative_goals: ["波譜法"]
        verification_criteria:
          - "實作球諧函數 (Spherical Harmonics) 轉換與譜空間的微分運算。"
          - "通過 Held-Suarez (1994) 動力核心標準測試，驗證大尺度環流特徵。"
          - "證明在平滑流場下，譜法的指數級收斂特性 (Exponential convergence)。"
        deliverables: ["spectral_core", "held_suarez_climatology"]

      - milestone_id: "M2.4"
        objective: "有限體積法 (Finite Volume Method) 與通量計算"
        qualitative_goals: ["有限體積法"]
        verification_criteria:
          - "實作守恆形式的有限體積離散，確保全局質量與能量嚴格守恆。"
          - "實作高階迎風通量方案 (如 WENO 或 MPDATA)。"
          - "通過斷裂波 (Breaking wave) 或氣旋發展測試，驗證其在處理大梯度時的無震盪特性。"
        deliverables: ["fv_core", "conservation_check_logs"]

  - phase_id: "P3"
    phase_name: "物理參數化方案開發與耦合"
    description: "將次網格尺度 (Subgrid-scale) 的物理過程參數化並與動力核心耦合。"
    milestones:
      - milestone_id: "M3.1"
        objective: "基礎物理參數化方案實作"
        qualitative_goals: ["物理參數化方案"]
        verification_criteria:
          - "實作長短波輻射傳輸 (RRTMG 或簡化方案)、邊界層渦流擴散 (PBL) 與大尺度凝結。"
          - "在單一氣柱 (Single Column Model, SCM) 模式下，與 ARM 或 GABLS 觀測數據進行對比驗證。"
        deliverables: ["scm_driver", "radiation_pbl_modules"]

      - milestone_id: "M3.2"
        objective: "動力與物理耦合及 3D 全球積分"
        qualitative_goals: ["全球大氣與氣候模型"]
        verification_criteria:
          - "完成 3D 全球大氣模型 (AGCM) 的耦合。"
          - "進行 30 天的自由積分，確保模型不崩潰 (No NaN/Inf)，且全球能量與水汽守恆。"
        deliverables: ["agcm_coupled", "30day_integration_plots"]

  - phase_id: "P4"
    phase_name: "中尺度動力擴展與高分辨率模擬"
    description: "擴展模型能力至中尺度 (Mesoscale)，支援非靜力與高分辨率。"
    milestones:
      - milestone_id: "M4.1"
        objective: "非靜力中尺度動力核心整合"
        qualitative_goals: ["中尺度動力"]
        verification_criteria:
          - "引入垂直聲波與重力波的完全可壓縮非靜力方程組。"
          - "實作隱式或分裂顯式 (Split-explicit) 垂直積分以放寬 CFL 限制。"
          - "通過中尺度對流系統 (MCS) 理想化測試 (如 Weisman-Klemp 超級單體測試)。"
        deliverables: ["nonhydrostatic_core", "supercell_test_results"]

