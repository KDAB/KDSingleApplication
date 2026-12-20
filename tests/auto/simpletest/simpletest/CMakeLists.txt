# This file is part of KDSingleApplication.
#
# SPDX-FileCopyrightText: 2020 Klarälvdalens Datakonsult AB, a KDAB Group company <info@kdab.com>
#
# SPDX-License-Identifier: MIT
#
# Contact KDAB at <info@kdab.com> for commercial licensing options.
#
set(simpletest_SRCS main.cpp)
add_executable(
    simpletest
    ${simpletest_SRCS}
)
kdsingleapplication_set_compiler_flags(simpletest)
target_link_libraries(
    simpletest Qt::Widgets kdsingleapplication
)
