#!/usr/bin/env python
import os
import sys

# from build import generate_singleton_helper

# godot-cpp no longer bundles a default API and aborts unless `api_version` or
# `custom_api_file` is given. A SConscript's exported variables are not read for
# `custom_api_file`, so the default has to be injected through ARGUMENTS.
# The custom dump is used because it is the only one declaring CSharpScript,
# which hfsm2/src/state_config.cpp casts to under IF_MONO.
if "custom_api_file" not in ARGUMENTS and "api_version" not in ARGUMENTS:
    ARGUMENTS["custom_api_file"] = "gdextension_dependencies/extension_api.4.3.dev.json"
if "build_profile" not in ARGUMENTS:
    ARGUMENTS["build_profile"] = "build_profile.json"

env = SConscript("gdextension_dependencies/godot-cpp/SConstruct")

lib_name = "libhfsm2"

# Generate Singleton helper
# api_path = env.get("custom_api_file", "gdextension_dependencies/godot-cpp/gdextension/extension_api.json")
# generate_singleton_helper(api_path)

# For the reference:
# - CCFLAGS are compilation flags shared between C and C++
# - CFLAGS are for C-specific compilation flags
# - CXXFLAGS are for C++-specific compilation flags
# - CPPFLAGS are for pre-processor flags
# - CPPDEFINES are for pre-processor defines
# - LINKFLAGS are for linking flags


cpp_paths = [
    "hfsm2/",
    "hfsm2/src/",
    "hfsm2/src/transitions/",
    "hfsm2/src/transitions/variable_expressions/",
]
sources = Glob("hfsm2/*.cpp") + Glob("hfsm2/src/*.cpp") + Glob("hfsm2/src/transitions/*.cpp") + Glob("hfsm2/src/transitions/variable_expressions/*.cpp")

if env["target"] == "editor" or env["target"] == "template_debug":
    cpp_paths.append("hfsm2/editor/")

    sources = sources + Glob("hfsm2/editor/*.cpp")

# tweak this if you want to use different folders, or more folders, to store your source code in.
env.Append(CPPPATH=cpp_paths)

env.Append(LIBS=[])
env.Append(LIBPATH=[])

env.Append(
    CPPDEFINES=[
        "GDEXTENSION_BUILD",
        "GDE_COMPATIBILITY_ENABLED",
        "MODULE_MONO_ENABLED",
    ]
)

if "debug" in env["target"]:
    env.Append(CPPDEFINES=["TOOLS_ENABLED"])


# # Require C++20
# if env.get("is_msvc", False):
#     env["CXXFLAGS"]=["/std:c++20"]
# else:
#     env["CXXFLAGS"]=["-std:c++20"]


# TODO:: 目前以 dev_build 确定是否为完整版本
if env["dev_build"]:
    pass


def get_bin_file(env):
    output_bin_folder = "bin"
    if env["platform"] == "macos":
        output_bin_folder = "demo/addons/com.daylily_zeleen.hfsm2/bin"
        return f'{output_bin_folder}/{lib_name}.{env["platform"]}.{env["target"]}.framework/{lib_name}.{env["platform"]}.{env["target"]}'
    elif env["platform"] == "ios":
        if env["ios_simulator"]:
            return f'{output_bin_folder}/{lib_name}.{env["platform"]}.{env["target"]}.simulator.a'
        else:
            return f'{output_bin_folder}/{lib_name}.{env["platform"]}.{env["target"]}.a'
    else:
        return f'{output_bin_folder}/{lib_name}{env["suffix"]}{env["SHLIBSUFFIX"]}'


bin_file = get_bin_file(env)

library = env.SharedLibrary(bin_file, source=sources)

extension_file = "demo/addons/com.daylily_zeleen.hfsm2/hfsm2.gdextension"


def on_complete(target, source, env):
    # 更新版本号
    f = open(extension_file, "r", encoding="utf8")
    lines = f.readlines()
    f.close()

    version: str = open("version", "r").readline().strip()

    for i in range(len(lines)):
        if lines[i].startswith('version = "') and lines[i].endswith('"\n'):
            lines[i] = f'version = "{version}"\n'
            break

    f = open(extension_file, "w", encoding="utf8")
    f.writelines(lines)
    f.close()


complete_command = Command("complete", library, on_complete)
Depends(complete_command, library)
Default(complete_command)
