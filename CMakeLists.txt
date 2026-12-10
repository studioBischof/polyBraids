cmake_minimum_required(VERSION 3.22)

project(MacroSix VERSION 0.5.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if (MSVC)
    add_compile_options(/Zc:__cplusplus)
    add_compile_definitions(_USE_MATH_DEFINES)
endif()

add_subdirectory(vendor/JUCE)


# Braids DSP, compiled at its native 96 kHz / 24-sample block size.
add_library(braids_dsp STATIC
    vendor/eurorack/braids/analog_oscillator.cc
    vendor/eurorack/braids/digital_oscillator.cc
    vendor/eurorack/braids/macro_oscillator.cc
    vendor/eurorack/braids/resources.cc
    vendor/eurorack/stmlib/utils/random.cc
)

target_include_directories(braids_dsp PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/vendor/eurorack
)

target_compile_definitions(braids_dsp PRIVATE TEST)

if (MSVC)
    target_compile_options(braids_dsp PRIVATE /W0 /bigobj)
endif()

file(GLOB MACROSIX_PRESET_FILES RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} "presets/*.xml")
if (MACROSIX_PRESET_FILES)
    juce_add_binary_data(MacroSixPresets SOURCES ${MACROSIX_PRESET_FILES})
endif()

juce_add_plugin(MacroSix
    COMPANY_NAME "studioBischof"
    PRODUCT_NAME "polyBraids"
    VERSION ${PROJECT_VERSION}
    BUNDLE_ID "com.studiobischof.polybraids"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS TRUE
    COPY_PLUGIN_AFTER_BUILD FALSE
    PLUGIN_MANUFACTURER_CODE Bjrn
    PLUGIN_CODE PBrD
    FORMATS VST3 Standalone
    VST3_CATEGORIES "Instrument"
)

target_sources(MacroSix PRIVATE
    src/PluginProcessor.cpp
    src/PluginEditor.cpp
)

target_include_directories(MacroSix PRIVATE
    src
    ${CMAKE_CURRENT_SOURCE_DIR}/shared
    vendor/eurorack
    vendor/sst-filters/include
    vendor/sst-basic-blocks/include
)

target_compile_definitions(MacroSix PRIVATE
    POLY_VERSION_STRING="${PROJECT_VERSION}"
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0
    JUCE_REPORT_APP_USAGE=0
    SIMDE_UNAVAILABLE=1
)

target_link_libraries(MacroSix PRIVATE
    MacroSixPresets
    braids_dsp
    juce::juce_audio_utils
    juce::juce_dsp
    juce::juce_gui_extra
    juce::juce_recommended_config_flags
    juce::juce_recommended_warning_flags
)

# Offline render harness: plays a note through the processor and writes a WAV.
juce_add_console_app(MacroSixRender
    PRODUCT_NAME "MacroSixRender"
)

target_sources(MacroSixRender PRIVATE
    src/RenderTest.cpp
    src/PluginProcessor.cpp
    src/PluginEditor.cpp
)

target_include_directories(MacroSixRender PRIVATE
    src
    ${CMAKE_CURRENT_SOURCE_DIR}/shared
    vendor/eurorack
    vendor/sst-filters/include
    vendor/sst-basic-blocks/include
)

target_compile_definitions(MacroSixRender PRIVATE
    POLY_VERSION_STRING="${PROJECT_VERSION}"
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_REPORT_APP_USAGE=0
    SIMDE_UNAVAILABLE=1
)

target_link_libraries(MacroSixRender PRIVATE
    MacroSixPresets
    braids_dsp
    juce::juce_audio_utils
    juce::juce_dsp
    juce::juce_audio_formats
    juce::juce_gui_extra
    juce::juce_recommended_config_flags
)
