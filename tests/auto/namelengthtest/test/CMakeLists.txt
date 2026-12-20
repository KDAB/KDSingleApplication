# This file is part of KDSingleApplication.
#
# SPDX-FileCopyrightText: 2020 Klarälvdalens Datakonsult AB, a KDAB Group company <info@kdab.com>
#
# SPDX-License-Identifier: MIT
#
# Contact KDAB at <info@kdab.com> for commercial licensing options.
#
add_executable(
    tst_namelengthtest
    ../tst_namelengthtest.cpp
)
target_compile_definitions(tst_namelengthtest PRIVATE KDSINGLEAPPLICATION_BINARY_DIR="${CMAKE_BINARY_DIR}/bin/")
kdsingleapplication_set_compiler_flags(tst_namelengthtest)
target_link_libraries(
    tst_namelengthtest Qt::Test
)
add_test(NAME tst_namelengthtest COMMAND tst_namelengthtest)
