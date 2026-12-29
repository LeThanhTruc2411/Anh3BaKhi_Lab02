<!-- discovery-metadata: cs=0 xaml=4 deps=1 -->

# Project Context

- Project root: `D:\\UiPath\\Anh3BaKhi_Lab02`
- Project: `Anh3BaKhi_Lab02` — Windows Process, Visual Basic expressions, Studio `27.0.208.0`, target framework `Windows`.
- Entry point: `Main.xaml`.
- Workflows present: `Main.xaml`, `ValidateInput.xaml`, `CalcShippingFee.xaml`, `CalcDiscount.xaml`.
- Coded workflows/source files: none (`.cs=0`, excluding `.local` and `.codedworkflows`).
- Dependency count: 1 — `UiPath.System.Activities [26.12.0]`.
- Global constants: `gc_MaxDiscountRate=0.15`, `gc_GoldRate=0.05`, `gc_SilverRate=0.03`.
- Existing project contract: preserve workflow names, Visual Basic, Windows target framework, dependency versions, asset `UELMart_FreeShipThreshold` in folder `Shared`, and existing workflow argument mappings.
- Validation/build requirement: after workflow edits, run per-file `uip rpa validate` and then project-level `uip rpa build`.
- Runtime constraint: do not run `Main.xaml` automatically because it uses interactive Input Dialog activities; the user runs the manual test cases in Studio.
