# This file is part of KDSingleApplication.
#
# SPDX-FileCopyrightText: 2020 Klarälvdalens Datakonsult AB, a KDAB Group company <info@kdab.com>
#
# SPDX-License-Identifier: MIT
#
# Contact KDAB at <info@kdab.com> for commercial licensing options.
#
set(stresstest_SRCS main.cpp)
add_executable(
    stresstest
    ${stresstest_SRCS}
)
kdsingleapplication_set_compiler_flags(stresstest)
target_link_libraries(
    stresstest Qt::Widgets kdsingleapplication
)
