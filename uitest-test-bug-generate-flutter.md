file tree:
.
├── [projectname]-oldversion/
├── [porjectname]-newversion/
├── uitest_bugfix_process.md (Source Primary)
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
                │   └── bug-description.md
                └── tests/
                    ├── ...
                    └── appium-uitest/
                        ├── ...
                        └── testcase/
                            ├── ...
                            ├── app.android.properties
                            ├── test-pass2pass.py (target 1)
                            └── test-fail2pass.py (target 2)
# test-pass2pass.py file modify
1. find the desired ui in both (old and new versions) from the source code according to the process file uitest_bugfix_process.md (Source Primary)
2. since this is a flutter project, you should add segments or any other things to the components which could find content desc in the compiled android apk, sometimes the they have subnode and and they will force to combine to hint, remember to use stack or other method.
3. according to the process file's 存量功能 process and the accessibility id that you generate, you may write the test case in to file test-pass2pass.py
4. you only can use the method from the appium in the smart_coordinate_finder.py like click and find and click or scroll


# test-fail2pass.py file modify
1. find the desired ui in both (old and new versions) from the source code according to the process file uitest_bugfix_process.md (Source Primary)
2. since this is a flutter project, if the components do not have content desc you should add segments or any other things to the components which could find content desc in the compiled android apk, sometimes the they have subnode and and they will force to combine to hint, remember to use stack or other method.
3. according to the process file's (bug 测试用例) process and the accessibility id that you generate, you may write the test case in to file test-pass2pass.py
4. you only can use the method from the appium in the smart_coordinate_finder.py like click and find and click or scroll


Generate the summary


# HAVE TO DO
1. All the test editing should in the feature-bugfix-[projectname]/ folder blow
3. All the test ui should contains accessibility
4. do not run the command that could generate apk, user will do it manually