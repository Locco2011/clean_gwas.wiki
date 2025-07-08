---
# 目录
- [1 概念](#1-概念)
- [2 系统及环境要求、安装配置及参考文件下载](#2-系统及环境要求、安装配置及参考文件下载)
- [3 常规使用方法](#3-常规使用方法)

# 1 概念 

LDSC 是 “Linkage Disequilibrium Score Regression” 的缩写，是一种遗传统计方法，最初由 Bulik-Sullivan 等人（2015）提出，用于从 GWAS（全基因组关联研究）总结统计数据中估计： 

SNP遗传率（SNP heritability）：即表型中有多少变异可以由全基因组的 SNPs 解释。 

遗传相关性（genetic correlation）：衡量两种性状是否共享遗传基础。 

**使用此方法，请引用**

> `参考文章1`[LD Score regression distinguishes confounding from polygenicity in genome-wide association studies](https://pubmed.ncbi.nlm.nih.gov/25642630/) 

> `参考文章2`[An atlas of genetic correlations across human diseases and traits](https://pubmed.ncbi.nlm.nih.gov/26414676/) 

> `参考文章3`[Partitioning heritability by functional annotation using genome-wide association summary statistics](https://pubmed.ncbi.nlm.nih.gov/26414678/) 

> `参考文章4`[Linkage disequilibrium-dependent architecture of human complex traits shows action of negative selection](https://pubmed.ncbi.nlm.nih.gov/28892061/) 

> `参考文章5`[LD Hub: a centralized database and web interface to perform LD score regression that maximizes the potential of summary level GWAS data for SNP heritability and genetic correlation analysis](https://pubmed.ncbi.nlm.nih.gov/27663502/)
---
# 2 系统及环境要求、安装配置及参考文件下载

## 2.1 系统及环境要求

`系统要求:`**Ubuntu-20.04** 

`环境要求:`**Python 3.10.18**

## 2.2 安装配置

> `官方`: [ldsc](https://github.com/bulik/ldsc) 

> `升级版`: [ldsc](https://github.com/belowlab/ldsc/tree/2-to-3) 

> `压缩安装包`: [压缩安装包](https://pan.baidu.com/s/1NWSRjvT55CXR5QQPYQgjFA?pwd=4xzw) 

```bash
unzip ldsc.zip
sudo rm -rf ldsc.zip
cd 
mv -f ~/ldsc/ .
cd ldsc
conda env create --file environment.yml
conda activate ldsc
./ldsc.py -h
./munge_sumstats.py -h
```
## 2.3 参考文件下载

> `eur_w_ld_chr`: [eur_w_ld_chr](https://pan.baidu.com/s/1-OsjlnZAZ4Mh5cCpaqlWug?pwd=ge5v) 

> `w_hm3.snplist`: [w_hm3.snplist](https://pan.baidu.com/s/1Bx6Eh26jcEUyrHTlsBtQ0A?pwd=jzn8) 
---
# 3 常规使用方法

## 3.1 ldsc文件标准格式.sumstats.gz（STEP1.sh）

**请使用hg37的GWAS，如果为hg38的gwas，请先转化为hg37**

```bash
# 数据已通过clean预处理为标准格式
python munge_sumstats.py \
--sumstats ABCD.txt \
--N-col N \
--out ABCD \
--merge-alleles w_hm3.snplist
```

```bash
sudo nano STEP1.sh
sudo chmod +x STEP1.sh
./STEP1.sh
```

## 3.2 Heritability and the LD Score Regression Intercept（STEP2.sh）

```bash
python ldsc.py \
--h2 ABCD.sumstats.gz \
--ref-ld-chr eur_w_ld_chr/ \
--w-ld-chr eur_w_ld_chr/ \
--out ABCD_h2
```

```bash
sudo nano STEP2.sh
sudo chmod +x STEP2.sh
./STEP2.sh
```

## 3.3 LD Score Regression（STEP3.sh）

```bash
python ldsc.py \
--rg ABCD.sumstats.gz,EFGH.sumstats.gz \
--ref-ld-chr eur_w_ld_chr/ \
--w-ld-chr eur_w_ld_chr/ \
--out ABCD_EFGH
```

```bash
sudo nano STEP3.sh
sudo chmod +x STEP3.sh
./STEP3.sh
```

## 3.4 循环处理.txt为LDSC标准格式文件.sumstats.gz（STEP4.sh）

```bash
# mkdir raw
# mkdir format_ldsc
# 将.txt文件放入./raw
# PY_SCRIPT_PATH="/path/to/your/ldsc/munge_sumstats.py"
# SNP_LIST_PATH="/path/to/your/ldsc/eur_w_ld_chr/w_hm3.snplist"
# RAW_DATA_DIR="./raw"
# OUTPUT_DIR="./format_ldsc"
sudo apt-get update
sudo apt-get install parallel
sudo nano STEP4.sh
sudo chmod +x STEP4.sh
./STEP4.sh
```

## 3.5 循环Heritability and the LD Score Regression Intercept（STEP5.sh）

```bash
# mkdir h2
# LDSC_PY_PATH="/path/to/your/ldsc/ldsc.py"            
# REF_LD_PATH="/path/to/your/ldsc/eur_w_ld_chr/"      
# INPUT_DIR="./format_ldsc"                           
# MAIN_OUTPUT_DIR="./h2"   
sudo apt-get update
sudo apt-get install parallel
sudo nano STEP5.sh
sudo chmod +x STEP5.sh
./STEP5.sh
```

## 3.6 循环LD Score Regression，两两配对（STEP6.sh）

```bash
# 所有性状相互rg，例如有4个，那就是4*4=16次
# mkdir rg
# LDSC_PY_PATH="/path/to/your/ldsc/ldsc.py"            
# REF_LD_PATH="/path/to/your/ldsc/eur_w_ld_chr/"      
# INPUT_DIR="./format_ldsc"                           
# MAIN_OUTPUT_DIR="./rg"                                 
sudo apt-get update
sudo apt-get install parallel
sudo nano STEP6.sh
sudo chmod +x STEP6.sh
./STEP6.sh
```

## 3.7 循环LD Score Regression，一对配对多（STEP7.sh）

```bash
# 固定性状与其他性状进行rg
# FIXED_TRAIT_FILE="/path/to/your/fixed_trait.sumstats.gz" # 固定性状文件
# LDSC_PY_PATH="/path/to/your/ldsc/ldsc.py"                # ldsc.py 脚本的绝对或相对路径
# REF_LD_PATH="/path/to/your/ldsc/eur_w_ld_chr/"           # LD参考文件和权重文件所在目录
# INPUT_DIR="./format_ldsc"                                # 其他性状的输入文件目录
# MAIN_OUTPUT_DIR="./results_rg"                           # 输出rg目录
# mkdir results_rg                                         # 创建results_rg文件夹 
sudo nano STEP7.sh
sudo chmod +x STEP7.sh
./STEP7.sh
```

---
