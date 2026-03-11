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
2. since this is a ios project, you should add accessibilityIdentifier(for uikit) or accessibilityLabel(for uikit) or .accessibility(for swift) any other things to the components which could find content-desc in the compiled ios app, sometimes the app contains embeded web, just ignore that test, skip to the next one
3. according to the process file's 存量功能 process and the accessibility id that you generate, you may write the test case in to file test-pass2pass.py
4. you only can use the method from the appium in the smart_coordinate_finder.py like click and find and click or scroll


# test-fail2pass.py file modify
1. find the desired ui in both (old and new versions) from the source code according to the process file uitest_bugfix_process.md (Source Primary)
2. since this is a ios project, you should add accessibilityIdentifier(for uikit) or accessibilityLabel(for uikit) or .accessibility(for swift) any other things to the components which could find content-desc in the compiled ios app, sometimes the app contains embeded web, just ignore that test, skip to the next one
3. according to the process file's (bug 测试用例) process and the accessibility id that you generate, you may write the test case in to file test-pass2pass.py
4. you only can use the method from the appium in the smart_coordinate_finder.py like click and find and click or scroll


Generate the summary


# HAVE TO DO
1. All the test editing should in the feature-bugfix-[projectname]/ folder blow
3. All the test ui should contains accessibility
4. do not run the command that could generate apk, user will do it manually