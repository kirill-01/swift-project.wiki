## Prepare system

- Install QT5
- Install ClickHouse server
- Install MySQL server
- Install crossbar

## Configure modules

Edit **modules_list.env** file to set modules list to build ( space separated )

## Build modules

Before building you need to use **qtchooser** to define QT distr

```bash
./build_all.sh -qt=qt5
```

## Install packages

Copy packages directory with content to target system and install it

```bash
sudo ./install_all.sh
```

## Set config values

