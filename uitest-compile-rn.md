File tree:
.
├── [projectname]-oldversion/
├── [porjectname]-newversion/
├── uitest_bugfix_process.md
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
                            ├── test-pass2pass.py
                            └── test-fail2pass.py
# flutter project build
1. Check the user prompt, if the user specific which project should build, you should build that project only.
for example:
    if user input(should contain[projectname]+[version]): build 4.7.0, but at the same tree level have 5.3.0, you should only build 4.7.0, do not build others.

1. Assert already in the project root, should assert in the right version of the project
2. You may first investigate the versions from the project and install the required version:
    - Gradle version
    - JVM
    - npm version
3. You may now go to the react native project root and install the required packages first by using: npm install
4. Then you should run npx react-native start and  npx react-native run-android commands to generate the apk file and install it to the emulator
5. After that you should edit app.android.properties from both bugfix and feature-impl that could let appium to test the app
6. Show summary:
   - Success build and have debug apk file
   - Errors fixed
   - Errors remaining
   - New errors introduced

# HAVE TO DO
1. if encounter any error during the process above you may fix the error and redo the unsuccessful process until it works.
2. you should stop fixing if: 
   - same error persists after 3 attempts 
   - User requests pause

