## Getting Started with Organization

First, I made this directory within the `Onoclea_Population_Genetics`
folder of the Suissa Lab Project Space.

```{text}
mkdir Onoclea_Pop_Gen_Field_Samples_Only_09_23_2026
cd Onoclea_Pop_Gen_Field_Samples_Only_09_23_2026
mkdir raw_data
mkdir analysis 
```

## Conda Environments

I decided to use two separate conda environments using
`Miniconda3/24.7.1-0`.

```{bash}
module load Miniconda3/24.7.1-0
conda --version
conda 25.5.1
```

-   Conda environments are stored under
    `/home/dprater6/miniconda3/envs/`.
-   They are not stored inside this project directory unless created
    with `conda create --prefix` or `conda create -p`.
-   The environment was created from the login node; computational
    analyses should later be submitted through SLURM rather than run on
    the login node.

### ipyrad environment

Used the pre-existing personal Conda environment named `ipyrad`.

```{bash}
Environment name: ipyrad
Environment location: /home/dprater6/miniconda3/envs/ipyrad
ipyrad version: 0.9.105
Python version: 3.12.11
```

```{bash}
[dprater6@rockylogin Onoclea_Pop_Gen_Field_Samples_Only_09_23_2026]$ conda env list

# conda environments:
#
base                   /home/dprater6/miniconda3
ipyrad                 /home/dprater6/miniconda3/envs/ipyrad
snps                   /home/dprater6/miniconda3/envs/snps
stacks                 /home/dprater6/miniconda3/envs/stacks
```



### Stacks environment

Created a new conda environment for Stacks.

```{bash}
conda create -n stacks -c conda-forge -c bioconda stacks
```

Stacks is weird as there isn't a direct way to see the version of the program itself, but you can see the different commands. So I am pretty sure it works. 

```{bash}
[dprater6@rockylogin Onoclea_Pop_Gen_Field_Samples_Only_09_23_2026]$ conda activate stacks
(stacks) [dprater6@rockylogin Onoclea_Pop_Gen_Field_Samples_Only_09_23_2026]$ stacks --version
-bash: stacks: command not found
(stacks) [dprater6@rockylogin Onoclea_Pop_Gen_Field_Samples_Only_09_23_2026]$ Stacks --version
-bash: Stacks: command not found
(stacks) [dprater6@rockylogin Onoclea_Pop_Gen_Field_Samples_Only_09_23_2026]$ which process_radtags
~/miniconda3/envs/stacks/bin/process_radtags
(stacks) [dprater6@rockylogin Onoclea_Pop_Gen_Field_Samples_Only_09_23_2026]$ process_radtags --version
process_radtags 2.68                                                                                                    
```