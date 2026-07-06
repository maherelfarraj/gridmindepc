# PV_Mind Cockpit (GridMind EPC)

Lightweight GridMind EPC Solar PV + BESS Configuration Platform.

## Product Direction

- **System Name:** PV_Mind Cockpit  
- **Parent Brand:** GridMind EPC  
- **Purpose:** Quick PV and PV+BESS sizing, yield, CAPEX, BOM, SLD preview, and report generation.  
- **Build Target:** Lovable MVP prompt for a smaller, focused platform before the full enterprise suite.  

### Recommendation

Build **PV_Mind Cockpit first** as the fast-launch MVP product. Keep the larger GridMind EPC Suite as the future enterprise version.

## Platform Scope (MVP)

GridMind EPC  
└── PV_Mind Cockpit  
&nbsp;&nbsp;&nbsp;&nbsp;├── Project Intake  
&nbsp;&nbsp;&nbsp;&nbsp;├── PV Configurator  
&nbsp;&nbsp;&nbsp;&nbsp;├── BESS Configurator  
&nbsp;&nbsp;&nbsp;&nbsp;├── Stringing & Inverter Check  
&nbsp;&nbsp;&nbsp;&nbsp;├── Yield Estimate  
&nbsp;&nbsp;&nbsp;&nbsp;├── CAPEX Estimate  
&nbsp;&nbsp;&nbsp;&nbsp;├── SLD Preview  
&nbsp;&nbsp;&nbsp;&nbsp;├── BOM / BOQ  
&nbsp;&nbsp;&nbsp;&nbsp;├── Reports  
&nbsp;&nbsp;&nbsp;&nbsp;└── Admin Settings

## Why This MVP First

- Faster to build and test in Lovable
- Easier to explain and sell to early users
- Reduces risk before the full enterprise EPC suite
- Can become a module inside the larger GridMind EPC platform

## Full Lovable Prompt

Paste the prompt below into Lovable:

> PV_Mind Cockpit — Lightweight GridMind EPC Solar PV + BESS Configuration Platform  
> • Build a smaller focused platform called PV_Mind Cockpit under the GridMind EPC brand.  
> • This is not the full GridMind EPC enterprise suite.  
> • This is a lightweight MVP platform for creating, sizing, validating, and exporting PV and PV+BESS project configurations.  
> • Do not build CRM, procurement, construction, SCADA, cybersecurity, EAITF, complex approval chains, or full enterprise admin hierarchy in this version.  
> • Focus only on project creation, PV sizing, BESS sizing, stringing and inverter validation, yield estimate, CAPEX estimate, BOM / BOQ summary, simple SLD preview, exportable project report, and basic admin settings.  
> • Use clean React, Tailwind, shadcn/ui, and lucide icons.  
> • No demo project data. No hardcoded sample project. No Coming Soon pages. No dead buttons. No NaN values. No Infinity values. Show “Needs Input” when fields are missing.  
> 1. App Name  
> • System name: PV_Mind Cockpit  
> • Brand subtitle: A GridMind EPC Solar Design & Configuration Cockpit  
> 2. Main Routes  
> • /dashboard  
> • /projects  
> • /projects/new  
> • /projects/[project_id]  
> • /projects/[project_id]/pv-configurator  
> • /projects/[project_id]/bess-configurator  
> • /projects/[project_id]/stringing  
> • /projects/[project_id]/yield  
> • /projects/[project_id]/capex  
> • /projects/[project_id]/bom  
> • /projects/[project_id]/sld  
> • /projects/[project_id]/reports  
> • /admin/settings  
> • Every route must open a real page.  
> 3. Sidebar Navigation  
> • Dashboard  
> • Projects  
> • New Project  
> • PV Configurator  
> • BESS Configurator  
> • Stringing  
> • Yield Estimate  
> • CAPEX Estimate  
> • BOM / BOQ  
> • SLD Preview  
> • Reports  
> • Admin Settings  
> 4. Dashboard  
> • Total Projects  
> • Total PV DC Capacity MWp  
> • Total PV AC Capacity MWac  
> • Projects with BESS  
> • Total BESS Power MW  
> • Total BESS Energy MWh  
> • Total Estimated CAPEX  
> • Average DC/AC Ratio  
> • Average Specific Yield  
> • Export-Ready Projects  
> • Incomplete Projects  
> • Add charts: Projects by type, Capacity by project, CAPEX breakdown, Yield estimate by project.  
> 5. New Project Wizard  
> • Create a multi-step wizard: Project Info, Capacity, PV Module, Inverter, Structure, BESS Optional, Site Conditions, Yield Assumptions, CAPEX Assumptions, Review & Create.  
> • Project Info fields: Project Name, Client Name, Country, City, Site Address, Latitude, Longitude, Currency, Project Type: PV Only / PV + BESS, Project Stage: Feasibility / Design / Tender / Construction / O&M, Notes.  
> • Capacity fields: PV DC Capacity MWp, PV AC Capacity MWac, Export Limit MW, DC/AC Ratio calculated.  
> • Formula: DC/AC Ratio = PV DC Capacity MWp / PV AC Capacity MWac.  
> • PV Module fields: Module Technology, Module Manufacturer, Module Model, Module Power Wp, Module Voc, Module Vmp, Module Isc, Module Imp, Max System Voltage, Temperature Coefficient Voc, Degradation Rate.  
> • Inverter fields: Inverter Type, Inverter Manufacturer, Inverter Model, Inverter Rated Power kW, Max DC Voltage, MPPT Count, Max Current per MPPT, Max Strings per MPPT, Physical DC Connector Inputs, AC Output Voltage, Efficiency %.  
> • Structure fields: Structure Type, Tilt Angle, Row Pitch, Ground Coverage Ratio, Foundation Type, Tracker Required.  
> • BESS Optional fields: BESS Power MW, BESS Energy MWh, Battery Chemistry, PCS Rating MW, Container Size MWh, Round Trip Efficiency %, Depth of Discharge %, Daily Cycles, Cooling Method, Fire System Required.  
> • Site Conditions fields: Site Area, Site Area Unit, Terrain Type, Soil Type, Flood Risk, Grid Distance, Access Road Required, Water Available.  
> • Yield Assumptions fields: Specific Yield kWh/kWp, POA Irradiance, Total Loss %, Availability %, Year 1 Degradation %, Annual Degradation %, Project Life Years.  
> • CAPEX Assumptions fields: Module Cost, Inverter Cost, Structure Cost, BESS Cost, Civil Cost, Electrical Cost, Engineering Cost, Contingency %.  
> 6. PV Calculation Engine  
> • PV DC Capacity Wp = PV DC Capacity MWp × 1,000,000  
> • PV AC Capacity kW = PV AC Capacity MWac × 1,000  
> • Number of Modules = PV DC Capacity Wp / Module Power Wp  
> • Corrected Cold Voc = Module Voc × Cold Temperature Correction Factor  
> • Modules per String = Max System Voltage / Corrected Cold Voc  
> • Number of Strings = Number of Modules / Modules per String  
> • Strings per MPPT = Max Current per MPPT / Module Imp  
> • Strings per Inverter = MPPT Count × Strings per MPPT  
> • Inverter Quantity by AC = PV AC Capacity kW / Inverter Rated Power kW  
> • Inverter Quantity by String = Number of Strings / Strings per Inverter  
> • Final Inverter Quantity = MAX(Inverter Quantity by AC, Inverter Quantity by String)  
> • Transformer Quantity = PV AC Capacity MWac / Transformer Station Rating MW  
> • Validate: string voltage must not exceed max system voltage; MPPT current must not exceed max current per MPPT; configured strings must not exceed physical connector inputs; DC/AC ratio above 1.45 should show clipping warning.  
> 7. BESS Calculation Engine  
> • BESS Duration = BESS Energy MWh / BESS Power MW  
> • BESS Container Quantity = BESS Energy MWh / Container Size MWh  
> • PCS Quantity = BESS Power MW / PCS Rating MW  
> • Usable Energy = BESS Energy MWh × Depth of Discharge × Round Trip Efficiency  
> • Annual BESS Discharge Energy = Usable Energy × Daily Cycles × 365  
> • BESS Losses = BESS Energy MWh × 365 × (1 - Round Trip Efficiency)  
> 8. Yield Estimate Engine  
> • Gross PV Energy MWh/year = PV DC Capacity MWp × Specific Yield kWh/kWp  
> • Net PV Energy MWh/year = Gross PV Energy × (1 - Total Loss %)  
> • Energy Sold to Grid = Net PV Energy  
> • Performance Ratio = Net PV Energy / (PV DC Capacity MWp × POA Irradiance)  
> • Capacity Factor = Net PV Energy / (PV AC Capacity MWac × 8760)  
> • Energy Year N = Year 1 Energy × (1 - Annual Degradation)^(N - 1)  
> • Lifetime Energy = SUM energy over project life  
> • If BESS enabled: Net Export Energy = Direct PV Export + Annual BESS Discharge Energy - BESS Losses  
> • Show charts: Monthly energy estimate, Loss summary, 25-year degradation curve, PV vs BESS export.  
> 9. CAPEX Engine  
> • PV Module CAPEX = Number of Modules × Module Cost  
> • Inverter CAPEX = Final Inverter Quantity × Inverter Cost  
> • Structure CAPEX = PV DC Capacity MWp × Structure Cost per MWp  
> • BESS CAPEX = BESS Energy MWh × BESS Cost per MWh  
> • Civil CAPEX = PV DC Capacity MWp × Civil Cost per MWp  
> • Electrical CAPEX = PV AC Capacity MWac × Electrical Cost per MWac  
> • Subtotal CAPEX = PV Module CAPEX + Inverter CAPEX + Structure CAPEX + BESS CAPEX + Civil CAPEX + Electrical CAPEX + Engineering Cost  
> • Contingency = Subtotal CAPEX × Contingency %  
> • Total CAPEX = Subtotal CAPEX + Contingency  
> • CAPEX per MWp = Total CAPEX / PV DC Capacity MWp  
> • CAPEX per MWac = Total CAPEX / PV AC Capacity MWac  
> • Simple LCOE = Total CAPEX / Lifetime Energy  
> 10. BOM / BOQ  
> • Auto-generate BOM items: PV modules, inverters, mounting structure, trackers if enabled, piles / foundation, DC cables, AC cables, MV cables, connectors, combiner boxes if used, transformers, switchgear, SCADA device placeholder, weather station, earthing, lightning protection, BESS containers if enabled, PCS if enabled, EMS if enabled, fire system if enabled.  
> • Each item must show: Category, Description, Unit, Quantity, Unit Cost, Total Cost, Notes.  
> 11. Simple SLD Preview  
> • For PV Only: PV Array → DC Combiner / String Input → Inverter → AC Busbar → Transformer → Meter → Grid.  
> • For PV + BESS: PV Array → Inverter → AC Busbar → Transformer → Grid; BESS Container → PCS → AC Busbar.  
> • Show labels: PV DC Capacity, AC Capacity, Number of Inverters, Transformer Voltage, BESS MW / MWh, Export Limit.  
> • Add button: Export SLD Preview. If export is not real PDF, show preview drawer and toast.  
> 12. Reports  
> • Create report previews: Project Summary Report, PV Configuration Report, Stringing Validation Report, BESS Configuration Report, Yield Estimate Report, CAPEX Estimate Report, BOM / BOQ Report, SLD Preview Report.  
> • Each report must have: Generate Preview, Download Placeholder, Save to Reports, Status: Draft / Ready / Exported. No dead buttons.  
> 13. Admin Settings  
> • Allow admin to manage: Module library, Inverter library, Structure library, Cost assumptions, Yield assumptions, Currency, Company profile, Users, Basic permissions.  
> • Keep roles simple: Admin, Engineer, Cost Engineer, Viewer.  
> 14. Validation and Export Lock  
> • Project is export-ready only if: Project name exists, PV DC capacity exists, PV AC capacity exists, Module power exists, Module Voc exists, Inverter rating exists, MPPT count exists, Max current per MPPT exists, Yield assumptions exist, CAPEX assumptions exist, and if BESS enabled, BESS MW and MWh exist.  
> • Locked message: 🔒 Export Locked: Complete required PV, BESS, yield, and CAPEX inputs before exporting.  
> • Ready message: [PV_MIND PROJECT READY FOR EXPORT]  
> 15. UI Requirements  
> • Use premium clean interface: Navy / slate sidebar, white cards, blue / emerald KPI cards, amber warning cards, red validation blockers, responsive layout, sticky calculation panel, stepper wizard, tables, simple charts, toasts, drawers, modals.  
> 16. Final Acceptance Criteria  
> • PV_Mind Cockpit launches as a smaller platform.  
> • New Project wizard works.  
> • PV Only and PV + BESS work.  
> • PV stringing calculations work.  
> • Inverter sizing works.  
> • BESS sizing works.  
> • Yield estimate works.  
> • CAPEX estimate works.  
> • BOM auto-generates.  
> • SLD preview renders.  
> • Reports generate previews.  
> • Admin settings work.  
> • No demo project is hardcoded.  
> • No dead buttons.  
> • No Coming Soon pages.  
> • No NaN values.  
> • No Infinity values.

## Product Roadmap Recommendation

- **PV_Mind Cockpit:** MVP / fast launch / easy to sell
- **GridMind EPC Suite:** enterprise version / full lifecycle platform
- **Best naming choice:** PV_Mind Cockpit
- **Alternative options:** PV Mind Studio, PV Mind EPC, PV Mind Configurator, PV Mind Solar Cockpit