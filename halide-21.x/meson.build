project('halide toolchain', 'cpp',
    version: '21.0.0-1')

cc = meson.get_compiler('cpp', native: true)

halide_inc = include_directories('include')

if build_machine.system() == 'windows'
    halide_library_path = meson.current_source_dir() / 'lib/Release'
    # Halide.dll is in a different path, why?
    halide_dll_path = meson.current_source_dir() / 'bin/Release'
else
    halide_library_path = meson.current_source_dir() / 'lib'
endif

halide_lib = cc.find_library('Halide', dirs: halide_library_path)

halide_generator_dep = declare_dependency(
    sources: [
    'share/tools/GenGen.cpp',
    ],
    dependencies: halide_lib,
    include_directories: halide_inc,
    compile_args: '-fno-rtti',
    #native: true,
)

cxx = meson.get_compiler('cpp')

if host_machine.system() != 'windows'
    dl_lib = cxx.find_library('dl')
else
    dl_lib = []
endif

# Use _aligned_malloc instead of std::aligned_alloc
has_aligned_malloc = cxx.has_function('_aligned_malloc', prefix: '#include <cstdlib>')

if has_aligned_malloc
    message('MingW toolchain detected')
    halide_buffer_compile_args = ['-D', 'aligned_alloc(alignment,size)=_aligned_malloc(size, alignment)']
else
    halide_buffer_compile_args = []
endif

if meson.is_cross_build() and has_aligned_malloc
    halide_windows_runtime_lib = static_library('halide_msvc_crt',
        sources: [
            'share/utils/chkstk.s',
            'share/utils/fltused.cpp',
        ],
    )
else
    halide_windows_runtime_lib = []
endif

halide_runtime_dep = declare_dependency(
    include_directories: [
        'include',
        'share/tools',
    ],
    compile_args: halide_buffer_compile_args,
    link_with: [
        halide_windows_runtime_lib,
    ],
    dependencies: [
        dependency('libpng', required: false),
        dependency('libjpeg', required: false),
        dependency('threads'),
        dl_lib,
    ],
)
