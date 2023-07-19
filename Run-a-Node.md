## Running a Node
Download the latest release available for your operational system using the links available in the **[releases page](https://github.com/BitnetMoney/bitnet/releases)**. It is **VERY IMPORTANT** that you keep your node running the latest version of the software, and doing otherwise may have security implications and cause unintended forks and other problems.

Extract the contents of the file you downloaded inside the directory you want to store your node information. Make sure you have the correct authorization level to read/write in the folder you're storing your data, otherwise your node instance might not work. If you're on Linux, an example of how you can use `tar` to extract your node files below.

```
tar –xf Unix_Bitnet_v.X.X.X.tar.gz
```
*Replace `Unix_Bitnet_v.X.X.X.tar.gz` with the correct filename before executing the command.*

You can modify your node parameters by editing the `.config` file. If you are using Windows or Mac, you can do that by opening and saving the file using any text editor, and if you are on Linux, you can open and edit the file using the `nano` command. Use `CTRL+D` + `ENTER` to save your modifications, and `CTRL+X` to exit `nano`.
```
nano .config
```

After you have set your node parameters, you can start your node by executing the node start script. If you are using Windows, you can execute `Bitnet.cmd` by double-clicking on it, and if you are running it on a Linux or MacOS device, you can run:
  
```
bash Bitnet.sh
```

With your node running, you can run the console script to open the Javascript Console so you can control and interact with your node. On Windows devices, all you need to do is to run the `BitnetConsole.cmd` file, and on Linux or MacOS devices you can run:
  
```
bash BitnetConsole.sh
```