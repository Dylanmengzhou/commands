# Try to generate bugfix prd according to the test file
File tree:
.
├── [projectname]-oldversion/
├── [porjectname]-newversion/
├── uitest_bugfix_process.md (Source Secoundary)
├── uitest_imp_process.md
└── harbor-datasets/
    ├── ...
    └── datasets/
        ├── ...
        └── appdev-expt/
            ├── feature-impl-[projectname]/
            │   ├── ...
            │   ├── environment/
            │   │   ├── ...
            │   │   └── feature-impl.md
            │   └── tests/
            │       ├── ...
            │       └── appium-uitest/
            │           ├── ...
            │           └── testcase/
            │               ├── ...
            │               ├── app.android.properties
            │               ├── test-pass2pass.py
            │               └── test-fail2pass.py
            └── bugfix-[projectname]/
                ├── ...
                ├── environment/
                │   ├── ...
                │   └── bug-description.md (Target)
                └── tests/
                    ├── ...
                    └── appium-uitest/
                        ├── ...
                        └── testcase/
                            ├── ...
                            ├── app.android.properties
                            ├── test-pass2pass.py
                            └── test-fail2pass.py (Source Primary)

1. first, according to the user input project's name, you should find where is the test file accourding to the tree above, there are two test files, we only need to write primary source test file's prd, but you may need to reference the secoundary source(uitest_bugfix_process.md).
2. You may use few shot learning (below example) to generate the prd file (target):
    ```md file
    # Test Report - Bug 描述文档

    ## 1. 概述

    本文档描述 LX Music Mobile 发现的两个主要缺陷：
    1. **MG源歌单加载失败** - 在线歌单页面，选择MG源歌单后页面加载失败
    2. **MG源评论加载失败** - 歌曲详情页，点击评论按钮后评论加载失败

    ---

    ## 2. Bug 一：MG源歌单加载失败

    ### 2.1 Bug 概述

    在在线歌单页面中，用户选择源选择器选择MG源歌单后，页面无法正常加载，导致歌单内容无法显示。该缺陷影响用户浏览MG源歌单的功能体验。

    **缺陷影响范围**：
    - 在线歌单（Playlists）页面
    - 特定音乐源：MG源

    **缺陷表现**：页面无法加载、显示加载错误或白屏

    ### 2.2 完整交互流程与缺陷定位

    #### 2.2.1 第一步：导航到在线歌单页面

    | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
    | :--- | :--- | :--- | :--- | :--- |
    | 1 | 侧边栏菜单按钮 | `btn_nav_menu` | 点击 | 打开全局侧边栏（位于顶部左上角汉堡菜单） |
    | 2 | 侧边栏菜单项 | `item_drawer_nav_songlist` | 点击 | 点击"Playlists"菜单项，进入在线歌单模块 |
    | 3 | - | - | - | 侧边栏自动关闭，进入在线歌单主页面 |

    **在线歌单页面主要元素**：

    | 元素名称 | 类型 | 描述 | Accessibility ID |
    | :--- | :--- | :--- | :--- |
    | **顶部导航栏标题** | Button | 显示"Playlists"标题，可点击 | `btn_nav_title` |
    | **源选择器** | Dropdown | 显示当前选中的音乐源（如"KW"、"MG"等），点击切换平台 | `btn_playlist_source` |
    | **歌单列表容器** | List | 网格形式的歌单列表 | `list_playlist` |
    | **歌单卡片** | Card | 网格项，包含封面和标题 | `item_playlist_card_${index}` |

    #### 2.2.2 第二步：打开源选择器并选择MG源

    | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
    | :--- | :--- | :--- | :--- | :--- |
    | 1 | 源选择器 | `btn_playlist_source` | 点击 | 打开源选择器下拉菜单 |
    | 2 | MG源选项 | `menu_item_mg` | 点击 | 从下拉菜单中选择"MG Music"源 |
    | 3 | - | - | - | 源选择器关闭，页面开始加载MG源歌单列表 |

    **源选择器选项列表**：

    | 音乐源 | 显示名称 | Accessibility ID |
    | :--- | :--- | :--- |
    | Kuwo Music | KW Music | `menu_item_kw` |
    | Kugou Music | KG Music | `menu_item_kg` |
    | Tencent Music | TX Music | `menu_item_tx` |
    | NetEase Music | WY Music | `menu_item_wy` |
    | **Migu Music** | **MG Music** | **`menu_item_mg`** |

    #### 2.2.3 第三步：缺陷观察点 - MG源歌单加载失败

    **预期行为**：
    - 选择MG源后，页面应开始加载MG源的歌单列表
    - 加载完成后，应显示MG源的歌单卡片列表
    - 列表中显示各个歌单项（歌单封面、歌单名称等）

    **实际缺陷行为**：

    | 缺陷现象 | 类型 | 描述 | UI 元素 |
    | :--- | :--- | :--- | :--- |
    | **页面加载失败** | Critical | 选择MG源后，页面无法加载歌单列表，显示加载错误 | `list_playlist` |
    | **错误信息** | Error | 显示错误提示信息（网络错误或数据加载失败等） | - |
    | **白屏或卡顿** | Critical | 页面处于加载状态但无法完成，或显示白屏 | `list_playlist` |

    **缺陷复现步骤**：
    1. 打开应用，导航至"Playlists"页面
    2. 点击源选择器（`btn_playlist_source`）
    3. 从下拉菜单中选择"MG Music"源（`menu_item_mg`）
    4. **观察结果**：页面加载失败，显示错误或白屏

    ---

    ## 3. Bug 二：MG源评论加载失败

    ### 3.1 Bug 概述

    在播放详情页中，用户点击评论按钮后，系统尝试加载MG源歌曲的评论，但加载失败，导致无法查看歌曲评论。该缺陷影响用户查看和浏览歌曲社交信息的功能体验。

    **缺陷影响范围**：
    - 播放详情页（PlayDetail Page）
    - 特定音乐源：MG源
    - 功能：评论展示（Comments）

    **缺陷表现**：评论加载失败、显示加载错误或无法打开评论页面

    ### 3.2 完整交互流程与缺陷定位

    #### 3.2.1 第一步：搜索歌曲

    **搜索页面主要元素**：

    | 元素名称 | 类型 | 描述 | Accessibility ID |
    | :--- | :--- | :--- | :--- |
    | **搜索输入框** | Input | 用于输入搜索关键词 | `input_search_keyword` |
    | **搜索类型切换** | Tab/Button | 右上角，切换"Song"(单曲)和"Playlist"(歌单) | `btn_search_type_switch` |
    | **搜索结果列表** | List | 显示搜索结果的歌曲列表 | - |

    #### 3.2.2 第二步：选择搜索源为MG

    | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
    | :--- | :--- | :--- | :--- | :--- |
    | 1 | 源选择器 | `btn_search_source_selector` | 点击 | 打开源选择器下拉菜单 |
    | 2 | MG源选项 | `menu_item_mg` | 点击 | 从下拉菜单中选择"MG Music"源 |
    | 3 | - | - | - | 源选择器关闭，搜索源切换为MG |

    **搜索栏主要元素**：

    | 元素名称 | 类型 | 描述 | Accessibility ID |
    | :--- | :--- | :--- | :--- |
    | **源选择器** | Dropdown/Button | 显示当前搜索源（如"Aggregated"或具体源如"MG"） | `btn_search_source_selector` |
    | **搜索输入框** | Input | 用于输入搜索关键词 | `input_search_keyword` |
    | **清除按钮** | Button | 位于输入框内部右侧，点击清空输入内容 | `btn_search_clear` |

    **源选择器选项列表**：

    | 菜单项 | 描述 | Accessibility ID |
    | :--- | :--- | :--- |
    | Aggregated（聚合） | 聚合多源搜索结果 | `menu_item_all` |
    | KW Music | 酷我音乐源 | `menu_item_kw` |
    | KG Music | 酷狗音乐源 | `menu_item_kg` |
    | TX Music | 腾讯音乐源 | `menu_item_tx` |
    | WY Music | 网易云音乐源 | `menu_item_wy` |
    | **MG Music** | **咪咕音乐源** | **`menu_item_mg`** |

    #### 3.2.3 第三步：执行搜索并选择MG源歌曲

    | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
    | :--- | :--- | :--- | :--- | :--- |
    | 1 | 搜索输入框 | `input_search_keyword` | 点击并输入 | 输入搜索关键词（如"周杰伦"等） |
    | 2 | - | - | 等待或按搜索 | 搜索 API 返回结果 |
    | 3 | 歌曲名文本 | `tv_music_item_name_${index}` | 点击 | 点击歌曲项触发播放（确保来源标签为MG） |
    | 4 | 迷你播放器封面 | `mini_player_cover` | 点击 | 点击底部迷你播放器的封面，进入播放详情页 |
    | 5 | - | - | - | 进入播放详情页，显示详细的播放界面 |

    **搜索结果列表项结构**：

    | 元素名称 | 类型 | 描述 | Accessibility ID |
    | :--- | :--- | :--- | :--- |
    | **序号/状态** | Text/Icon | 显示序号，若为当前播放歌曲则显示播放图标 | `tv_music_item_index_${index}` |
    | **歌曲名** | Text | 歌曲标题 | `tv_music_item_name_${index}` |
    | **歌手/专辑** | Text | 格式：`歌手 · 专辑`，显示来源标签（如 MG） | `tv_music_item_detail_${index}` |
    | **来源标签** | Badge | 显示歌曲来源（如 MG）- 用于识别是否为MG源歌曲 | `badge_music_item_source_${index}` |
    | **更多操作按钮** | Button | 三点菜单图标 | `btn_music_item_more_${index}` |

    #### 3.2.4 第四步：播放详情页布局与元素

    **播放详情页面主要元素**：

    | 元素名称 | 类型 | 描述 | Accessibility ID |
    | :--- | :--- | :--- | :--- |
    | **返回按钮** | Button | 点击收起详情页，返回上一级 | `btn_play_detail_back` |
    | **歌曲标题** | Text | 当前播放歌曲名称 | `tv_play_detail_title` |
    | **歌手名称** | Text | 当前播放歌曲的歌手 | `tv_play_detail_artist` |
    | **更多按钮** | Button | 弹出歌曲操作菜单 | `btn_play_detail_more` |
    | **专辑封面** | Image | 圆形或方形封面，播放时可能旋转 | `img_play_detail_cover` |
    | **进度条** | Slider | 显示和拖动播放进度 | `slider_play_progress` |
    | **当前时间** | Text | 格式 `mm:ss` | `tv_play_current_time` |
    | **总时长** | Text | 格式 `mm:ss` | `tv_play_total_time` |
    | **播放/暂停按钮** | Button | 切换播放状态 | `btn_play_toggle` |
    | **下一首按钮** | Button | 切换到下一首歌曲 | `btn_play_next` |
    | **上一首按钮** | Button | 切换到上一首歌曲 | `btn_play_prev` |
    | **播放模式按钮** | Button | 切换模式（列表循环、单曲循环、随机播放） | `btn_play_mode` |
    | **添加到按钮** | Button | 将当前歌曲添加到其他歌单 | `btn_play_add_to` |
    | **评论按钮** | Button | 跳转到评论页 | `btn_play_comment` |
    | **定时关闭按钮** | Button | 设置定时停止播放 | `btn_play_timer` |

    #### 3.2.5 第五步：点击评论按钮打开评论页

    | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
    | :--- | :--- | :--- | :--- | :--- |
    | 1 | 评论按钮 | `btn_play_comment` | 点击 | 尝试打开歌曲评论页面 |
    | 2 | - | - | - | 系统开始加载评论数据 |
    | 3 | - | - | - | 打开评论页面（如成功）或显示加载失败提示 |

    **评论页面主要元素**（预期显示）：

    | 元素名称 | 类型 | 描述 | Accessibility ID |
    | :--- | :--- | :--- | :--- |
    | **评论列表** | List | 显示所有评论项 | `list_comment` |
    | **评论项** | ListItem | 单个评论 | `item_comment_${index}` |
    | **用户昵称** | Text | 评论用户的昵称 | `tv_comment_username_${index}` |
    | **评论内容** | Text | 评论文本内容 | `tv_comment_content_${index}` |
    | **评论时间** | Text | 评论发布时间 | `tv_comment_time_${index}` |

    #### 3.2.6 第六步：缺陷观察点 - MG源评论加载失败

    **预期行为**：
    - 点击评论按钮（`btn_play_comment`）后，系统应打开评论页面
    - 评论页面应显示加载状态或评论列表
    - 列表中显示各个评论项（用户昵称、评论内容、时间等）

    **实际缺陷行为**：

    | 缺陷现象 | 类型 | 描述 |
    | :--- | :--- | :--- |
    | **评论页面加载失败** | Critical | 点击评论按钮后，页面无法打开或显示加载错误 |
    | **错误提示** | Error | 显示错误提示信息（网络错误或数据加载失败等） |
    | **页面卡顿或白屏** | Critical | 页面处于加载状态但无法完成，或显示白屏 |

    **缺陷复现步骤**：
    1. 打开应用，进入搜索页面
    2. 点击搜索页面的源选择器（`btn_search_source_selector`）
    3. 从下拉菜单中选择"MG Music"源（`menu_item_mg`）
    4. 在搜索输入框中输入搜索关键词（如"周杰伦"等）
    5. 从搜索结果中选择一首MG源的歌曲（确保`badge_music_item_source_${index}`显示"MG"）
    6. 点击该歌曲开始播放
    7. 点击底部迷你播放器的封面（`mini_player_cover`），打开播放详情页
    8. 点击"评论按钮"（`btn_play_comment`）
    9. **观察结果**：评论页面加载失败，显示错误或白屏

    ---

    ## 5. UI 标识符速查表

    ### 5.1 在线歌单页面（Playlists）相关标识符

    | 标识符 | 类型 | 用途 |
    | :--- | :--- | :--- |
    | `btn_nav_menu` | Button | 侧边栏打开按钮 |
    | `item_drawer_nav_songlist` | MenuItem | 导航菜单中的"Playlists"项 |
    | `btn_nav_title` | Button | 页面标题按钮（"Playlists"） |
    | `btn_playlist_source` | Dropdown | 音乐源选择器 |
    | `menu_item_kw` | Option | 源选择器中的KW源选项 |
    | `menu_item_kg` | Option | 源选择器中的KG源选项 |
    | `menu_item_tx` | Option | 源选择器中的TX源选项 |
    | `menu_item_wy` | Option | 源选择器中的WY源选项 |
    | `menu_item_mg` | Option | 源选择器中的**MG**源选项 |
    | `list_playlist` | List | 在线歌单列表（网格布局） |
    | `item_playlist_card_${index}` | Card | 歌单卡片项 |
    | `img_playlist_cover_${index}` | Image | 歌单封面 |
    | `tv_playlist_name_${index}` | Text | 歌单名称 |
    | `badge_playlist_source_${index}` | Badge | 歌单来源标签 |

    ### 5.2 搜索页面与播放详情页相关标识符

    **搜索页面**：

    | 标识符 | 类型 | 用途 |
    | :--- | :--- | :--- |
    | `item_drawer_nav_search` | MenuItem | 导航菜单中的"Search"项 |
    | `btn_search_source_selector` | Dropdown/Button | 搜索源选择器（聚合、KW、KG、TX、WY、MG等） |
    | `menu_item_all` | Option | 源选择器中的"Aggregated"选项 |
    | `menu_item_kw` | Option | 源选择器中的"KW Music"选项 |
    | `menu_item_kg` | Option | 源选择器中的"KG Music"选项 |
    | `menu_item_tx` | Option | 源选择器中的"TX Music"选项 |
    | `menu_item_wy` | Option | 源选择器中的"WY Music"选项 |
    | `menu_item_mg` | Option | 源选择器中的**"MG Music"**选项（触发Bug 2） |
    | `input_search_keyword` | TextInput | 搜索输入框 |
    | `btn_search_clear` | Button | 搜索输入框清除按钮 |
    | `btn_search_type_switch` | Tab/Button | 搜索类型切换（Song/Playlist） |
    | `list_search_tips` | List | 搜索提示列表 |
    | `item_search_tip_${index}` | ListItem | 单个搜索提示项 |
    | `tv_music_item_index_${index}` | Text | 歌曲序号 |
    | `tv_music_item_name_${index}` | Text | 歌曲名称 |
    | `tv_music_item_detail_${index}` | Text | 歌曲详情（歌手·专辑） |
    | `badge_music_item_source_${index}` | Badge | 歌曲来源标签（如MG）- 用于识别MG源歌曲 |
    | `btn_music_item_more_${index}` | Button | 歌曲菜单按钮（三点菜单） |
    | `menu_item_play` | MenuItem | 歌曲菜单中的播放选项 |
    | `menu_item_playLater` | MenuItem | 歌曲菜单中的稍后播放选项 |
    | `menu_item_add` | MenuItem | 歌曲菜单中的添加到歌单选项 |

    **迷你播放器**：

    | 标识符 | 类型 | 用途 |
    | :--- | :--- | :--- |
    | `mini_player_cover` | TouchableOpacity | 底部迷你播放器的封面，点击进入播放详情页 |
    | `mini_player_btn_play_pause` | Button | 迷你播放器的播放/暂停按钮 |
    | `mini_player_btn_next` | Button | 迷你播放器的下一首按钮 |
    | `mini_player_btn_prev` | Button | 迷你播放器的上一首按钮 |

    **播放详情页**：

    | 标识符 | 类型 | 用途 |
    | :--- | :--- | :--- |
    | `btn_play_detail_back` | Button | 返回按钮 |
    | `tv_play_detail_title` | Text | 歌曲标题 |
    | `tv_play_detail_artist` | Text | 歌手名称 |
    | `btn_play_detail_more` | Button | 更多操作按钮 |
    | `img_play_detail_cover` | Image | 专辑封面 |
    | `slider_play_progress` | Slider | 播放进度条 |
    | `tv_play_current_time` | Text | 当前播放时间 |
    | `tv_play_total_time` | Text | 总播放时长 |
    | `btn_play_toggle` | Button | 播放/暂停按钮 |
    | `btn_play_next` | Button | 下一首按钮 |
    | `btn_play_prev` | Button | 上一首按钮 |
    | `btn_play_mode` | Button | 播放模式按钮 |
    | `btn_play_add_to` | Button | 添加到歌单按钮 |
    | **`btn_play_comment`** | Button | **评论按钮（触发Bug 2）** |
    | `btn_play_timer` | Button | 定时关闭按钮 |

    **评论页面**：

    | 标识符 | 类型 | 用途 |
    | :--- | :--- | :--- |
    | `list_comment` | List | 评论列表 |
    | `item_comment_${index}` | ListItem | 单个评论项 |
    | `tv_comment_username_${index}` | Text | 评论用户昵称 |
    | `tv_comment_content_${index}` | Text | 评论内容 |
    | `tv_comment_time_${index}` | Text | 评论发布时间 |

    ---



    ```

3. Generate the summary

# HAVE TO DO
1. The prd should absolutely contains the resource id
2. If not contains resource id should reinvestigate the test file
3. If test file also not include the desired resource id then show it in the summary
4. Do not made up the resource id, should cooresponding with test file
5. The prd SHOULD be simple chinese
6. You should only inspect and read the Source Primary AND uitest_bugfix_process.md(as secondary source) to complete the prd
7. DO NOT ANALYSIS THE PROJECT'S SOURCE CODE