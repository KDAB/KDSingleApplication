# This file is part of KDSingleApplication.
#
# SPDX-FileCopyrightText: 2026 Klarälvdalens Datakonsult AB, a KDAB Group company <info@kdab.com>
#
# SPDX-License-Identifier: MIT
#
# Contact KDAB at <info@kdab.com> for commercial licensing options.
#
add_executable(
    tst_disconnectduringreadtest
    ../tst_disconnectduringreadtest.cpp
)
target_compile_definitions(
    tst_disconnectduringreadtest PRIVATE KDSINGLEAPPLICATION_BINARY_DIR="${CMAKE_BINARY_DIR}/bin/"
)
kdsingleapplication_set_compiler_flags(tst_disconnectduringreadtest)
target_link_libraries(
    tst_disconnectduringreadtest Qt::Test
)
add_test(NAME tst_disconnectduringreadtest COMMAND tst_disconnectduringreadtest)
