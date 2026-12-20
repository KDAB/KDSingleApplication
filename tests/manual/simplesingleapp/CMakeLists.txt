# This file is part of KDSingleApplication.
#
# SPDX-FileCopyrightText: 2020 Klarälvdalens Datakonsult AB, a KDAB Group company <info@kdab.com>
#
# SPDX-License-Identifier: MIT
#
# Contact KDAB at <info@kdab.com> for commercial licensing options.
#
add_executable(
    simplesingleapp
    main.cpp
)
kdsingleapplication_set_compiler_flags(simplesingleapp)
target_link_libraries(
    simplesingleapp Qt::Widgets kdsingleapplication
)
