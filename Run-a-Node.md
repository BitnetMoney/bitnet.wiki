Download the latest release available for your operational system using the links available in the **[releases page](https://github.com/BitnetMoney/bitnet/releases)**. It is **VERY IMPORTANT** that you keep your node running the latest version of the software, and doing otherwise may have security implications and cause unintended forks and other problems.

## Linux

Extract the contents of the file you downloaded inside the directory you want to store your node information. Make sure you have the correct authorization level to read/write in the folder you're storing your data, otherwise your node instance might not work.

```
tar –xf Unix_Bitnet_v.X.X.X.tar.gz
```
*Replace `Unix_Bitnet_v.X.X.X.tar.gz` with the correct filename before executing the command.*

You can modify your node parameters by editing the `.config` and the `Bitnet.sh` files using any text editor. Eg.:
```
nano .config
```

After you have set your node parameters, you can start your node by executing the node start script.
  
```
bash Bitnet.sh
```

With your node running, you can run the console script to open the Javascript Console so you can control and interact with your node.
  
```
bash BitnetConsole.sh
```