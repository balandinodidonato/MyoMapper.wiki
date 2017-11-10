## Build For macOS

### Requirements

- [X Code](https://developer.apple.com/xcode/)
- [Myo SDK for Mac](https://developer.thalmic.com/downloads)
- [JUCE](https://www.juce.com/get-juce)

### Process

- Move the Myo framework into `~/Library/Frameworks`.

  From terminal: `mv current-myo-framework-path ~/Library/Frameworks`

  If there is not any folder named Frameworks under `~/Library` then create one and move the Myo framework into it.

- Move the JUCE into `/Applications`.

  From terminal: `mv current-JUCE-path /Applications`

- Open `Myo Mapper.jucer`
- Verify that all modules are linked by clicking `config` -> `modules`
- Click `Save Project and Open in IDE`
- Build App


## Build For Windows

### Requirements
- [Microsoft Visual Studio Community 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48146)
- [Myo SDK for Windows](https://developer.thalmic.com/downloads)
- [JUCE](https://www.juce.com/get-juce)

### Process


1. Link Libraries

- Copy [path]\myo-sdk-win-0.9.0\bin\myo32.dll into C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin

`move [path]\myo-sdk-win-0.9.0\bin\myo32.dll C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin`

- Copy [path]\myo-sdk-win-0.9.0\bin\myo64.dll into C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin

`move [path]\myo-sdk-win-0.9.0\bin\myo64.dll C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\bin`

- Copy [path]\myo-sdk-win-0.9.0\myo-sdk-win-0.9.0\include\myo into C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\include

`move [path]\myo-sdk-win-0.9.0\myo-sdk-win-0.9.0\include\myo C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\include`

- Copy [path]\myo-sdk-win-0.9.0\myo-sdk-win-0.9.0\lib\myo32.lib into C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\lib

`move [path]\myo-sdk-win-0.9.0\myo-sdk-win-0.9.0\lib\myo32.lib C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\lib`

- Copy JUCE into C:\Program Files\JUCE\

`move [path]\JUCE C:\Program Files\JUCE\`


2. Open Myo Mapper.jucer with Projucer. Check all modules are linked by clicking *Config* -> *Myo Mapper*.
3. Select *Visual Studio 2015* -> *Save and Open in IDE*.
4. Compile Myo Mapper into Visual Studio Community 2015.

## Build Develop Branch for Windows 10 (Beta)

### Requirements
- [Visual Studio 2017](https://www.visualstudio.com/downloads/)
- [JUCE 5](https://juce.com/get-juce)
- [Myo SDK for Windows](https://developer.thalmic.com/downloads)

### Process
- Rename downloaded Myo SDK to `MyoSDK`
- Create the folder `C:/SDK` and move the renamed Myo SDK into this folder
- Open `Myo Maper.jucer` with the Projucer
- Select **Visual Studio 2017** as the exporter
- Press **Save and Open in IDE**
- Build **Myo Mapper** in the opened **Visual Studio 2017** project

If you have any issues, please [report an issue](https://github.com/balandinodidonato/MyoMapper/issues) or [contact the developer](info@balandinodidonato.com).