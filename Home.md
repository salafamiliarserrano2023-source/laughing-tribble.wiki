Welcome to the laughing-tribble wiki!
// ==========================================
// MI ECUALIZADOR PRO - ESTRUCTURA Y FUNCIONES
// ==========================================

[App_Metadata]
App_Name = "Mi Ecualizador Pro"
Developer = "Tavo Garcia[span_0](start_span)"[span_0](end_span)
UI_Theme = "Dark Mode / Modern Minimalist"

[Screen_Main_Interface]
Top_Bar = ["Menu_Button", "App_Title: Mi Ecualizador Pro", "Master_Power_Toggle (ON/OFF)"]
Equalizer_Section = {
    Type: "Interactive Frequency Sliders",
    Bands_Count: "Up to 21 Bands (31Hz, 63Hz, 125Hz, 250Hz, 500Hz, 1K, 2K, 4K, 8K, 16K)",
    Visualizer_Curve: "Real-time frequency response line graph at the bottom of sliders"
}

[Preset_Manager_Bar]
Current_Preset_Display = "Vpower* / Metal xBass / Mi Dispositivo"
Action_Buttons = [
    "Undo / Reset Button",
    "Save Preset Button",
    "Edit / Preset Manager (Reorder, Edit, Swipe to delete presets)"
]

[Dynamic_Effects_Modules]
Limiter_Module = {
    Switch: "Lim (ON/OFF)",
    Settings_Cog: "Opens Limiter configuration panel"
}
Multiband_Compressor_Module = {
    Switch: "Mbc (ON/OFF)",
    Settings_Cog: "Opens Multiband Compressor control panel"
}

[Master_Controls]
Volume_Slider = "Master Gain Slider with L|R (Left/Right balance indicator)"
Connected_Device_Info = "Bluetooth/Audio device tag"
Mini_Player = "Media playback bar (Track title, Artist, Play/Pause, Skip)"

[Advanced_Panel_1_Limiter_Compressor]
Knobs_Layout = [
    { Name: "Threshold", Range: "0 to -30 dB" },
    { Name: "Post Gain", Range: "0 to 10 dB" },
    { Name: "Ratio", Range: "1 to Infinity" },
    { Name: "Attack", Range: "Fast to Slow (100 ms)" },
    { Name: "Release", Range: "Fast to Slow (1000 ms)" }
]

[Advanced_Panel_2_Multiband_Crossover]
Controls = [
    { Section: "Low X-Over", Frequency: "120 Hz (Adjustable 60Hz to 1k2)" },
    { Section: "Hight X-Over", Frequency: "6.0 KHz (Adjustable 1k2 to 6k)" },
    { Option_Toggles: ["Bypass Switch", "Compact Mode Switch"] }
]

[Advanced_Panel_3_Settings_Audio_Pipeline]
Modes = ["Maximum", "Controlled", "Transparent"]
Pipeline_Flow = [
    "Gain IN",
    "Pre Equalizer",
    "Multiband Compressor",
    "Post Equalizer",
    "Limiter",
    "OUT"
]
Special_Feature = "Full Power - Extended Dynamics (Allows expanding dynamic range to +/- 10dB)"

// ==========================================
// FIN DE LA ESTRUCTURA TÉCNICA
// ==========================================
