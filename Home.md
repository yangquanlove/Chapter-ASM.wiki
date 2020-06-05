Welcome to the Chapter-ASM wiki!

1    先注释掉
// apply plugin: 'com.geektime.asm-plugin'
// classpath ("com.geektime.asm:asm-gradle-plugin:1.0") { changing = true }`
2    在Terminal窗口中输入 gradlew buildAndPublishToLocalMaven，编译成功的话，会在
C:\Users\*****\.m2\repository\com\geektime\asm\asm-gradle-plugin\1.0生成插件
3    恢复第一行注释的代码，编译工程，插件即可加入到编译中