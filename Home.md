# GOTM: ERSEM in a water column [(Instructions)](https://ersem.readthedocs.io/en/latest/tutorials/gotm.html#gotm-ersem-in-a-water-column)
Building instructions for GOTM-FABM-ERSEM are given [here](https://github.com/jsasaki-utokyo/ersem/wiki#installing-ersem-gotm-on-linux).

## Setting up L4 example

Clone the **ersem-setups** repository in the `~/Github/`, go to the **L4** directory, and link the executable **gotm** locally.

```bash
cd ~/Github
git clone https://github.com/jsasaki-utokyo/ersem-setups.git
cd ersem-setups/L4
ln -s ~/local/fabm-ifort/gotm/bin/gotm
``` 

## Executing L4 example

Execute **gotm** in the **L4** directory. Because of using **GOTM ver. 6**, the option `--ignore_unknown_config` is required.  

```bash
./gotm --ignore_unknown_config
```