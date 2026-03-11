# Try to generate implementation prd according to the test file
File tree:
.
├── [projectname]-oldversion/
├── [porjectname]-newversion/
├── uitest_bugfix_process.md
├── uitest_imp_process.md (Source Secoundary)
└── harbor-datasets/
    ├── ...
    └── datasets/
        ├── ...
        └── appdev-expt/
            ├── feature-impl-[projectname]/
            │   ├── ...
            │   ├── environment/
            │   │   ├── ...
            │   │   └── feature-impl.md (Target)
            │   └── tests/
            │       ├── ...
            │       └── appium-uitest/
            │           ├── ...
            │           └── testcase/
            │               ├── ...
            │               ├── app.android.properties
            │               ├── test-pass2pass.py
            │               └── test-fail2pass.py (Source Primary)
            └── bugfix-[projectname]/
                ├── ...
                ├── environment/
                │   ├── ...
                │   └── bug-description.md
                └── tests/
                    ├── ...
                    └── appium-uitest/
                        ├── ...
                        └── testcase/
                            ├── ...
                            ├── app.android.properties
                            ├── test-pass2pass.py
                            └── test-fail2pass.py

1. first, according to the user input project's name, you should find where is the test file accourding to the tree above, there are two test files, we only need to write primary source test file's prd, but you may need to reference secoundary source(uitest_bugfix_process.md).
2. You may use few shot learning (below example) to generate the prd file (target):
    ```md file
      # 新增功能 (New Features)
      ## 1. 概述

      本文档描述 LX Music Mobile 1.4.2 新增的两个主要功能：
      1. **重复歌曲列表** - 在"我的列表"模块中快速识别和删除重复歌曲
      2. **歌曲详情页快捷菜单** - 在歌曲操作菜单中直接打开歌曲详情页

      ---
      ## 3. 功能一：歌曲详情页快捷菜单 (Song Page Shortcut)

      ### 3.1 功能概述

      在歌曲操作菜单中新增"Song page"选项，用户可直接从菜单打开外部链接，查看该歌曲在音乐源平台上的详细信息页面（如QQ音乐、酷狗等）。

      该菜单项可在以下任何位置的歌曲菜单中使用：
      - **搜索页面** - 搜索结果中的歌曲
      - **我的列表** - 歌单中的歌曲
      - **排行榜** - 榜单中的歌曲
      - **在线歌单** - 在线歌单中的歌曲

      ### 3.2 完整交互流程

      #### 3.2.1 搜索页面（App启动即在搜索页）

      | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
      | :--- | :--- | :--- | :--- | :--- |
      | 1 | 侧边栏菜单按钮 | `btn_nav_menu` | 点击 | 打开全局侧边栏（位于顶部左上角汉堡菜单） |
      | 2 | 侧边栏菜单项 | `item_drawer_nav_search` | 点击 | 点击"Search"菜单项，进入搜索模块 |
      | - | - | - | - | 侧边栏自动关闭，进入搜索页面 |

      **搜索页面主要元素**：

      | 元素名称 | 类型 | 描述 | Accessibility ID |
      | :--- | :--- | :--- | :--- |
      | **顶部导航栏** | Header | 显示"Search"标题和搜索类型切换 | `tv_nav_title` |
      | **搜索输入框** | TextInput | 输入搜索关键词 | `input_search_keyword` |
      | **搜索提示列表** | List | 输入时显示的搜索建议 | `list_search_tips` |
      | **搜索结果列表** | List | 搜索返回的歌曲列表 | `list_search_results` |
      | **底部迷你播放器** | Component | 显示当前播放歌曲（若有） | `mini_player` |

      #### 3.2.2 第二步：执行搜索

      | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
      | :--- | :--- | :--- | :--- | :--- |
      | 1 | 搜索输入框 | `input_search_keyword` | 点击 | 打开虚拟键盘，进入搜索输入模式 |
      | 2 | 输入框 | `input_search_keyword` | 输入文本 | 输入搜索关键词（如"周杰伦"、"love"等） |
      | 3 | - | - | 等待 | 搜索 API 返回结果，列表自动刷新显示搜索结果 |
      | - | - | - | - | 搜索结果列表显示匹配的歌曲（若有） |

      **搜索结果列表项结构**：

      | 元素名称 | 类型 | 描述 | Accessibility ID |
      | :--- | :--- | :--- | :--- |
      | **更多操作按钮** | Button | 三点菜单图标，点击打开歌曲菜单 | `btn_music_item_more_${index}` |

      #### 3.2.2 打开歌曲菜单

      | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
      | :--- | :--- | :--- | :--- | :--- |
      | 1 | 更多操作按钮 | `btn_music_item_more_${index}` | 点击 | 打开歌曲操作菜单 |

      **歌曲操作菜单项**：

      | 菜单项 | 描述 | Accessibility ID |
      | :--- | :--- | :--- |
      | Play（播放） | 立即播放该歌曲 | `menu_item_play` |
      | Play Later（稍后播放） | 添加到播放队列末尾 | `menu_item_playLater` |
      | Add to ...（添加到歌单） | 弹出歌单选择对话框 | `menu_item_add` |
      | Share song（分享歌曲） | 分享歌曲到其他应用 | `menu_item_share` |
      | **Song page（歌曲页）** | **打开外部链接进入歌曲详情页** | **`menu_item_song_details`** |
      | Dislike（不喜欢） | 标记为不喜欢 | `menu_item_dislike` |

      #### 3.2.3 打开歌曲外部链接

      | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
      | :--- | :--- | :--- | :--- | :--- |
      | 1 | 菜单项 - 歌曲页 | `menu_item_song_details` | 点击 | 打开外部浏览器或应用，跳转到音乐源平台的歌曲页面 |
      | 2 | - | - | - | 跳转后进入外部链接（如 QQ音乐、酷狗等），显示歌曲详细信息 |

      **外部页面特征标识**：

      | 元素 | 说明 | 示例 |
      | :--- | :--- | :- |
      | **浏览器地址栏** | 显示歌曲源平台的 URL |
      | **页面标题** | 歌曲名 + 歌手名 + 平台名 | 如"晴天-周杰伦 - QQ音乐" |
      | **平台标志** | 音乐源平台的 Logo 或品牌元素 | QQ 音乐标志、酷狗标志等 |

      ---

      ## 2. 功能二：重复歌曲列表 (Duplicate Songs List)

      ### 2.1 功能概述

      用户可在"我的列表"的列表菜单中查看当前歌单中的重复歌曲（即歌曲名相同的歌曲），并支持多选删除。该功能帮助用户快速清理歌单中的重复项。与 PC 端的区别是：移动端新增了多选和批量删除的交互体验。

      **重复判定标准**：歌曲名称完全相同（不考虑歌手、来源等其他字段）

      ### 2.2 完整交互流程

      #### 2.2.1 第一步：从搜索页面添加歌曲到歌单（为重复功能做准备）

      **搜索并添加歌曲到歌单**：

      | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
      | :--- | :--- | :--- | :--- | :--- |
      | 1 | 搜索输入框 | `input_search_keyword` | 点击并输入 | 输入搜索关键词（如"周杰伦"），获取搜索结果 |
      | 2 | 搜索结果中的歌曲菜单按钮 | `btn_music_item_more_${index}` | 点击 | 打开歌曲操作菜单 |
      | 3 | "Add to ..."菜单项 | `menu_item_add` | 点击 | 弹出歌单选择对话框 |
      | 4 | 目标歌单（如"试听列表"或"我的收藏"） | `dialog_playlist_select_${index}` | 点击 | 选择目标歌单，将歌曲添加到该歌单 |
      | 5 | - | - | - | 歌曲成功添加，对话框关闭 |

      **说明**：重复函数需要歌单中有足够的歌曲数量才能测试重复清理功能。建议添加多首歌曲（包括名称相同的歌曲）到同一个歌单中。

      #### 2.2.2 第二步：导航到"我的列表"模块并打开歌单侧边栏

      | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
      | :--- | :--- | :--- | :--- | :--- |
      | 1 | 侧边栏菜单按钮 | `btn_nav_menu` | 点击 | 打开全局侧边栏（位于顶部左上角汉堡菜单） |
      | 2 | 侧边栏菜单项 | `item_drawer_nav_love` | 点击 | 点击"Collection"菜单项，进入我的列表模块 |
      | 3 | - | - | - | 侧边栏自动关闭，进入我的列表主页面 |

      **我的列表页面主要元素**：

      | 元素名称 | 类型 | 描述| Accessibility ID |
      | :--- | :--- |:------| :--- |
      | **顶部栏** | Header | 显示当前歌单名称、搜索按钮、菜单按钮 | `header_mylist` |
      | **歌单名称（可点击区域）** | TouchableOpacity | 当前展示的歌单名称（如"试听列表"、"我的收藏"），点击打开歌单侧边栏 | `tv_mylist_header_title_${listId}` |
      | **歌曲列表** | List | 当前歌单的歌曲展示区域 | `list_mylist_music` |

      **关键操作**：点击歌单名称打开侧边栏

      #### 2.2.3 第三步：打开歌单菜单并查找重复歌曲

      **歌单侧边栏的主要元素**：

      | 元素名称 | 类型 | 描述 | Accessibility ID |
      | :--- | :--- | :--- | :--- |
      | **歌单列表** | List | 所有已创建的歌单 | `list_drawer_playlists` |
      | **歌单项** | ListItem | 单个歌单，点击可切换到该歌单 | `item_drawer_playlist_${index}` |
      | **歌单名** | Text | 歌单的名称 | `tv_drawer_playlist_name_${index}` |
      | **歌单菜单按钮** | Button | 歌单项右侧的三点图标，点击打开歌单操作菜单 | `btn_drawer_playlist_menu_${index}` |

      **操作步骤**：

      | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明 |
      | :--- | :--- | :--- | :--- | :--- |
      | 1 | 歌单菜单按钮 | `btn_drawer_playlist_menu_${index}` | 点击 | 打开目标歌单的操作菜单（位于歌单名右侧的三点图标） |
      | 2 | 菜单项 - 查找重复 | `menu_item_find_duplicates` | 点击 | 触发重复歌曲扫描，弹出重复歌曲列表对话框 |

      **歌单菜单项完整列表**：

      | 菜单项 | 描述 | Accessibility ID |
      | :--- | :--- | :--- |
      | Create List（创建列表） | 创建新歌单 | `menu_item_new` |
      | Rename（重命名） | 重命名歌单 | `menu_item_rename` |
      | Sort Songs（排序歌曲） | 打开排序选项对话框 | `menu_item_sort` |
      | **Find Duplicates（查找重复）** | **打开重复歌曲列表对话框** | **`menu_item_find_duplicates`** |
      | Add Local Songs（添加本地歌曲） | 添加本地音乐文件 | `menu_item_local_file` |
      | Update/Sync（更新） | 同步歌单数据 | `menu_item_sync` |
      | Import（导入） | 导入外部歌单文件 | `menu_item_import` |
      | Export（导出） | 导出当前歌单 | `menu_item_export` |
      | Remove（删除） | 删除歌单 | `menu_item_remove` |
      | Duplicate（复制歌单） | 复制歌单 | `menu_item_duplicateMusic` |

      #### 2.2.4 第四步：重复歌曲列表对话框

      **对话框总体布局**：

      | 元素名称 | 类型 | 描述 | Accessibility ID |
      | :--- | :--- | :--- | :--- |
      | **对话框标题** | Text | 显示歌单名称（如"试听列表"） | `dialog_duplicates_title` |
      | **关闭按钮** | Button | 位于对话框右上角的 X 按钮，点击关闭对话框 | `dialog_btn_close` |
      | **重复歌曲列表** | List | 显示所有重复歌曲，每项包含歌曲信息和操作按钮；无重复歌曲时显示"The list is empty..." | `list_duplicate_songs` |
      | **歌曲项容器** | ListItem | 单个重复歌曲项，包含歌曲名、歌手、时长、来源标签、播放和删除按钮 | `item_duplicate_song_${index}` |
      | **删除按钮** | Button | 删除该歌曲的 X 按钮 | `btn_duplicate_song_delete_${index}` |
      | **空列表提示** | Text | 当没有重复歌曲时显示"The list is empty..." | `tv_duplicate_empty_message` |


      #### 2.2.5 第五步：删除重复歌曲

      **单曲删除**：

      | 步骤 | UI 元素 | Accessibility ID | 操作 | 说明              |
      |:---| :--- | :--- | :--- |:----------------|
      | 1  | 删除按钮 | `btn_duplicate_song_delete_${index}` | 点击 | 点击某个歌曲项右侧的 X 按钮 |
      | 2  | - | - | - | 歌曲被直接删除，列表更新    |

      **多曲删除**：

      | 步骤 | UI 元素    | Accessibility ID | 操作 | 说明 |
      |:---|:---------| :--- | :--- |:----------|
      | 1  | 点击多个重复歌曲 | `item_duplicate_song_${index}`  | 点击 | 依次点击选中多个重复歌曲项 |
      | 2  | 删除按钮     | `btn_duplicate_song_delete_${index}` | 点击 | 点击某个歌曲项右侧的 X 按钮 |
      | 3  | -        | - | - | 弹出确认对话框："Do you really want to remove the selected all songs?" |
      | 4  | 确认按钮     | `dialog_btn_confirm` | 点击 | 点击"YES, THAT'S RIGHT"确认删除 |
      | 5  | -        | - | - | 歌曲被删除，列表更新 |

      **特殊情况**：
      - 当歌单中**没有重复歌曲**时，对话框会显示"The list is empty..."提示文本（`tv_duplicate_empty_message`）

      ---



      ## 5. UI 标识符速查表


      ### 5.1 歌曲详情菜单相关标识符

      | 标识符 | 类型 | 用途 |
      | :--- | :--- | :--- |
      | `btn_music_item_more_${index}` | Button | 歌曲更多操作按钮（三点菜单） |
      | `menu_item_song_details` | MenuItem | 歌曲详情菜单项（Song page） |

      ### 5.2 重复歌曲功能相关标识符

      **搜索页面添加歌曲步骤所需标识符**：

      | 标识符 | 类型 | 用途 |
      | :--- | :--- | :--- |
      | `input_search_keyword` | TextInput | 搜索输入框 |
      | `btn_music_item_more_${index}` | Button | 搜索结果中的歌曲菜单按钮（三点菜单） |
      | `menu_item_add` | MenuItem | 歌曲菜单中的"添加到歌单"菜单项 |
      | `dialog_playlist_select_${index}` | ListItem | 歌单选择对话框中的歌单选项 |

      **重复歌曲功能标识符**：

      | 标识符 | 类型 | 用途 |
      | :--- | :--- | :--- |
      | `tv_mylist_header_title_${listId}` | TouchableOpacity | 我的列表页面歌单名称（点击打开侧边栏） |
      | `list_drawer_playlists` | List | 歌单侧边栏的歌单列表 |
      | `btn_drawer_playlist_menu_${index}` | Button | 侧边栏歌单项右侧的菜单按钮（三点图标） |
      | `menu_item_find_duplicates` | MenuItem | 查找重复歌曲菜单项 |
      | `dialog_duplicates_title` | Text | 重复歌曲对话框标题（显示歌单名称） |
      | `list_duplicate_songs` | List | 重复歌曲列表容器 |
      | `item_duplicate_song_${index}` | ListItem | 单个重复歌曲项 |
      | `tv_duplicate_song_name_${index}` | Text | 歌曲名文本 |
      | `tv_duplicate_song_artist_${index}` | Text | 歌手信息文本 |
      | `tv_duplicate_song_duration_${index}` | Text | 歌曲时长文本 |
      | `badge_duplicate_song_source_${index}` | Badge | 歌曲来源标签 |
      | `btn_duplicate_song_play_${index}` | Button | 歌曲播放按钮 |
      | `btn_duplicate_song_delete_${index}` | Button | 歌曲删除按钮（X 图标） |
      | `tv_duplicate_empty_message` | Text | 空列表提示文本（"The list is empty..."） |
      | `dialog_btn_close` | Button | 对话框关闭按钮（右上角 X） |
      | `dialog_btn_confirm` | Button | 删除确认按钮（"YES, THAT'S RIGHT"） |

      ---
    ```

3. Generate the summary

# HAVE TO DO
1. The prd should absolutely contains the resource id
2. If not contains resource id should reinvestigate the test file
3. If test file also not include the desired resource id then show it in the summary
4. Do not made up the resource id, should cooresponding with test file
5. The prd should be simple chinese