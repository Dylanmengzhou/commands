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
    ## 1. Bloomtune 新增功能
   ### 1.1 新增搜索歌曲并播放功能
   - **触发方式**：在应用底部导航栏，点击 "Search" 标签切换到搜索页面
   - **搜索页面布局**：
     - **Search 标签**（accessibility id: `Search`）：底部导航栏的搜索入口
     - **搜索栏**（accessibility id: `Search Bar`）：位于搜索页面顶部，点击后进入全文搜索输入界面
     - **搜索结果项**（accessibility id: `Search Result`）：显示搜索到的音乐列表，点击即可播放
     - **Home 标签**（accessibility id: `Home`）：底部导航栏的主页入口
     - **正在播放悬浮条**（accessibility id: `Now Playing`）：出现在页面底部，点击可展开完整播放器界面
   - **功能作用**：用户可以通过搜索关键词快速找到想听的歌曲，点击即可开始播放，播放后主界面底部会出现迷你播放条
   - **操作步骤**：
     1. 点击底部导航栏的 "Search" 标签，进入搜索页面
     2. 点击搜索栏，打开搜索输入界面
     3. 输入歌曲名称（如 "something just like this"）并提交
     4. 等待搜索结果加载完毕
     5. 点击第一个搜索结果，开始播放
     6. 点击 "Home" 返回主页，底部显示迷你播放条
   - **用户体验提升**：提供便捷的音乐搜索与一键播放体验，无需多余操作即可立即享受音乐
   - **适用场景**：当用户想快速找到并播放某首歌曲时，直接在搜索栏输入歌名即可

   ### 1.2 新增全屏歌词查看与管理功能
   - **触发方式**：在完整播放器界面，点击音符图标按钮进入歌词查看模式
   - **歌词界面布局**：
     - **Lyrics 按钮**（accessibility id: `Lyrics`）：位于播放器界面，音符图标，点击后展开全屏歌词视图
     - **歌词菜单按钮**（accessibility id: `Lyrics Menu`）：位于歌词界面右上角，铅笔图标，点击后弹出歌词管理菜单
     - **关闭歌词按钮**（accessibility id: `Close Lyrics`）：位于歌词界面左上角，下拉图标，点击后关闭歌词界面返回播放器
     - **关闭播放器按钮**（accessibility id: `Close Player`）：位于播放器界面左上角，下拉图标，点击后收起播放器
   - **功能作用**：用户可以在全屏模式下查看歌词，支持歌词菜单操作（如更换歌词来源），关闭后可返回迷你播放条状态
   - **操作步骤**：
     1. 点击底部迷你播放条，展开完整播放器界面
     2. 点击播放器内的音符（Lyrics）按钮，进入全屏歌词视图
     3. 点击右上角铅笔（Lyrics Menu）按钮，查看或更改歌词设置
     4. 点击左上角下拉（Close Lyrics）按钮，关闭歌词界面
     5. 点击左上角下拉（Close Player）按钮，收起播放器
   - **操作对比**：
     - 旧版本流程：歌词仅以小控件形式显示，无法全屏查看，无歌词菜单入口
     - 新版本流程：支持全屏沉浸式歌词视图，并提供歌词来源管理菜单
   - **用户体验提升**：全屏歌词视图让用户可以更沉浸地欣赏歌词内容；歌词菜单提供灵活的歌词管理能力
   - **适用场景**：当用户想专注阅读歌词、学习歌词内容或修改歌词来源时，使用全屏歌词功能最为便捷

   ### 1.3 新增资料库内容搜索功能
   - **触发方式**：在应用底部导航栏，点击 "Library" 标签切换到资料库页面，再点击搜索按钮
   - **资料库搜索布局**：
     - **Library 标签**（accessibility id: `Library`）：底部导航栏的资料库入口，显示用户的歌单、专辑、收藏等内容
     - **Library 搜索按钮**（accessibility id: `Library Search`）：位于资料库页面，点击后在页面内展开搜索栏
     - **关闭搜索按钮**（accessibility id: `Close Library Search`）：位于搜索栏旁，点击后收起搜索栏
   - **功能作用**：用户可以在资料库页面内快速搜索歌单、专辑或收藏内容，无需滚动翻找
   - **操作步骤**：
     1. 点击底部导航栏的 "Library" 标签，进入资料库页面
     2. 点击搜索（Library Search）按钮，展开搜索输入栏
     3. 输入搜索关键词（如 "test"）进行筛选
     4. 点击关闭搜索（Close Library Search）按钮，退出搜索模式
     5. 点击 "Home" 返回主页
   - **用户体验提升**：当资料库内容较多时，搜索功能大幅提高定位效率，避免用户在长列表中手动翻找
   - **适用场景**：当用户资料库中有大量歌单，想快速找到某个具体歌单时，使用搜索功能直接定位

   ### 1.4 新增设置页面存储管理与重置功能
   - **触发方式**：在应用主界面，点击设置（Settings）按钮进入设置页面
   - **设置页面布局**：
     - **Settings 按钮**（accessibility id: `Settings`）：位于主界面，点击进入应用设置页面
     - **Storage 列表项**（accessibility id: `Storage`）：位于设置页面中，点击进入存储管理子页面
     - **重置应用按钮**（accessibility id: `Reset Bloomee App`）：位于存储管理页面，点击后重置应用数据
     - **Storage 页面返回按钮**（accessibility id: `Back from Storage`）：位于存储页面左上角，点击返回设置页面
     - **Settings 页面返回按钮**（accessibility id: `Back from Settings`）：位于设置页面左上角，点击返回主页
   - **功能作用**：用户可以在设置页面中管理应用存储，并在需要时通过"重置应用"清空本地缓存和数据，恢复应用初始状态
   - **操作步骤**：
     1. 在主界面点击 "Settings" 按钮，进入设置页面
     2. 找到并点击 "Storage" 列表项，进入存储管理页面
     3. 点击 "Reset Bloomee App" 按钮，触发应用重置
     4. 点击左上角返回（Back from Storage）按钮，回到设置页面
     5. 点击左上角返回（Back from Settings）按钮，回到主页
   - **用户体验提升**：提供清晰的逐级导航路径，让用户可以方便地管理存储空间，出现问题时也可一键重置
   - **适用场景**：当应用出现异常、缓存占用过多或用户希望清空数据重新开始时，使用重置功能快速解决问题

   ### 1.5 新增离线内容刷新与搜索功能
   - **触发方式**：在应用底部导航栏，点击 "Offline" 标签切换到离线内容页面
   - **离线页面布局**：
     - **Offline 标签**（accessibility id: `Offline`）：底部导航栏的离线内容入口，显示已下载的音乐
     - **刷新下载按钮**（accessibility id: `Refresh Downloads`）：位于离线页面，点击后重新扫描并更新本地已下载的音乐列表
     - **搜索按钮**（accessibility id: `Search`）：位于离线页面，点击后展开搜索栏，用于在已下载音乐中搜索
   - **功能作用**：用户可以刷新本地已下载音乐列表，确保显示最新的离线内容；同时可以通过搜索功能在离线曲库中快速定位歌曲
   - **操作步骤（刷新下载）**：
     1. 点击底部导航栏的 "Offline" 标签，进入离线内容页面
     2. 点击 "Refresh Downloads" 按钮，等待刷新完成
     3. 点击 "Home" 返回主页
   - **操作步骤（离线搜索）**：
     1. 点击底部导航栏的 "Offline" 标签，进入离线内容页面
     2. 点击搜索（Search）按钮，展开离线搜索栏
     3. 点击返回按钮，退出搜索栏
     4. 点击 "Home" 返回主页
   - **用户体验提升**：刷新功能确保离线列表始终显示最新下载内容；搜索功能帮助用户在大量已下载歌曲中快速定位所需歌曲
   - **适用场景**：在无网络环境下，用户可以通过刷新确认最新离线曲库，并用搜索功能快速找到想听的歌曲
    ```

3. Generate the summary

# HAVE TO DO
1. The prd should absolutely contains the accessibilty id
2. If not contains accessibility id should reinvestigate the test file
3. If test file also not include the desired accessibility id then show it in the summary
4. Do not made up the accessibility id, should cooresponding with test file
5. The prd should be simple chinese