## Building from Source
To build from the source, you will need both **[Golang 1.19+](https://go.dev/dl/)** and a **C Compiler** installed to build Bitnet. If any of the two is missing or corrupt, your build will not work.
  
*You don't need to build from the source to run a local node. For that, you can just download the latest pre-built version for your operational system and use it to run your node. Go to the [the releases page](/BitnetMoney/bitnet/releases) for download links.*

### Linux and MacOS
You can build Bitnet in your Linux or MacOS device using the command below:

```
git clone https://github.com/masayoshikob/bitnet.git && cd bitnet && bash build.linux.sh
```
*Replace it with `bash build.mac.sh` if you're using a MacOS device.*

### Windows
You can build Bitnet in your Windows device using the command below:
```
git clone https://github.com/masayoshikob/bitnet.git ; cd bitnet ; .\build.win
```

This will open the Bitnet Build Assistant for Windows on your console, and you
can use the menu options to build Bitnet from your source code.