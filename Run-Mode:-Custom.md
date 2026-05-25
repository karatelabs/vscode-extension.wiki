> [!CAUTION]
> <b>These instructions are valid only for [Karate 1.5.2](https://github.com/karatelabs/karate/tree/v1/karate-robot).</b>
> The Windows desktop support is [not part of v2](https://github.com/karatelabs/karate/blob/main/docs/MIGRATION_GUIDE.md#desktop-automation-karate-robot).
> <br/> The instructions below are for the 2.X version of the [Karate VS Code Extension](https://marketplace.visualstudio.com/items?itemName=karatelabs.karate)
> <br/> Please [contact us](https://karatelabs.io/contact-us) if you have an enterprise or support requirement

You can get the specific version of Karate you need by following the instructions here: [Standalone JAR](https://github.com/karatelabs/karate/wiki/Get-Started:-Other-Runtime-Options#standalone-jar).

To use this in Visual Studio Code, you have to switch the "Run Mode" in the extension settings to use "custom" (instead of "bundled") as shown below. For instructions on how to get to the extension settings, refer to [this link](https://github.com/karatelabs/karate-vscode-extension/issues/14#issuecomment-1658142857).

<img height="300" src="https://github.com/karatelabs/karate-vscode-extension/assets/915480/7af37dda-2028-42b7-9c1f-fa6451547949">

<p>&nbsp;</p>

This is an example of using `karate.jar` in the workspace root:

`java -cp .;karate.jar com.intuit.karate.Main ${karateArgs}`

To add extra JAR files to the [classpath](https://karatelabs.github.io/karate/karate-netty/#custom-classpath) such as [Karate Robot](https://github.com/karatelabs/karate/wiki/Karate-Robot-Windows-Install-Guide) you can edit the value of the "Run: Mode Custom" to something like this:

`java -cp .;karate.jar;karate-robot.jar com.intuit.karate.Main ${karateArgs}`

You will need to use `:` (colon) instead of `;` (semicolon) if on Linux or a Mac.
