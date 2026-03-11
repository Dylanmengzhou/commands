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
      # Bug 文档：专辑收藏与歌曲下载功能异常

      ## Bug 描述
      在搜索页面使用 YTMusic 作为音源搜索专辑时，点击心形收藏按钮无法将专辑正确添加至资料库收藏列表；在专辑页面通过歌曲选项菜单触发下载后，离线标签页中无法找到已下载的歌曲。这是收藏与下载功能的逻辑 bug，收藏状态和下载内容未被正确持久化至对应列表。

      ---

      ## Bug 1：搜索专辑收藏后未出现在收藏列表

      ### 复现步骤
      1. 打开 Bloomee 应用
      2. 点击底部导航栏的 "Search" 标签（accessibility-id: `Search`）
      3. 点击搜索栏（accessibility-id: `Search Bar`），进入搜索输入界面
      4. 输入搜索关键词 "something just like this"
      5. 按 Enter 提交搜索，等待结果加载
      6. 在内容类型下拉框（accessibility-id: `Content Type`）中选择 "Albums"
      7. 点击搜索源按钮选择 "YTMusic"（accessibility-id: `YTMusic`），等待结果刷新
      8. 点击第一个搜索结果（accessibility-id: `Search Result`），进入专辑页面
      9. 点击心形收藏按钮（accessibility-id: `Favourite`）
      10. 点击返回，切换到 "Library" 标签（accessibility-id: `Library`），查看收藏列表

      ### 预期行为
      收藏列表中应显示刚刚收藏的专辑 "something just like this"

      ### 实际行为
      收藏列表为空，收藏操作未被持久化，专辑未出现在 Library 中

      ---

      ## Bug 2：下载歌曲后未出现在离线列表

      ### 复现步骤
      11. 打开 Bloomee 应用
      12. 点击底部导航栏的 "Search" 标签（accessibility-id: `Search`）
      13. 点击第一个搜索结果（accessibility-id: `Search Result`），进入专辑页面
      14. 点击第一首歌曲的选项按钮（accessibility-id: `Song Options`）
      15. 在弹出的选项菜单中点击下载按钮（accessibility-id: `Download`），等待下载完成
      16. 点击 "Home" 标签（accessibility-id: `Home`）返回主页
      17. 切换到 "Offline" 标签（accessibility-id: `Offline`），查看离线列表

      ### 预期行为
      下载完成后，"Offline" 页面中应显示该歌曲

      ### 实际行为
      离线列表为空，已下载的歌曲未出现在 Offline 标签页中

      ---

      ## UI 元素（Accessibility ID）

      | 元素 | Accessibility ID |
      |------|------------------|
      | 搜索导航标签 | `Search` |
      | 搜索栏 | `Search Bar` |
      | 内容类型下拉框 | `Content Type` |
      | Albums 下拉选项 | `Albums` |
      | YTMusic 搜索源按钮 | `YTMusic` |
      | 搜索结果第一项 | `Search Result` |
      | 心形收藏按钮 | `Favourite` |
      | 主页导航标签 | `Home` |
      | 资料库导航标签 | `Library` |
      | 歌曲选项按钮（三点菜单） | `Song Options` |
      | 下载按钮 | `Download` |
      | 离线内容导航标签 | `Offline` |

      ## 测试数据

      | 搜索关键词 | 内容类型 | 搜索源 |
      |------------|----------|--------|
      | something just like this | Albums | YTMusic |

      ## 修复涉及的文件
      18. `lib/ui/screens/search_screen.dart` - 为搜索结果列表项添加 accessibility ID（`Search Result`）
      19. `lib/ui/screens/album_screen.dart` - 为心形收藏按钮（`Favourite`）和歌曲选项按钮（`Song Options`）添加 accessibility ID
      20. `lib/logic/bloc/favourites_bloc.dart` - 修复收藏状态未持久化至资料库的问题
      21. `lib/logic/bloc/download_bloc.dart` - 修复下载完成后未更新离线列表的问题

    ```

3. Generate the summary

# HAVE TO DO
1. The prd should absolutely contains the accessibilty id
2. If not contains accessibility id should reinvestigate the test file
3. If test file also not include the desired accessibility id then show it in the summary
4. Do not made up the accessibility id, should cooresponding with test file
5. The prd SHOULD be simple chinese
6. You should only inspect and read the Source Primary AND uitest_bugfix_process.md(as secondary source) to complete the prd
7. DO NOT ANALYSIS THE PROJECT'S SOURCE CODE