---
# 目录
- [1. 概念](#1-概念)
- [2. 系统及环境要求、安装配置及参考文件下载](#2-系统及环境要求、安装配置及参考文件下载)
- [3. 常规使用方法及数据解读](#3-常规使用方法及数据解读)

# 1. 概念 
LDSC 是 “Linkage Disequilibrium Score Regression” 的缩写，是一种遗传统计方法，最初由 Bulik-Sullivan 等人（2015）提出，用于从 GWAS（全基因组关联研究）总结统计数据中估计： \
SNP遗传率（SNP heritability）：即表型中有多少变异可以由全基因组的 SNPs 解释。 \
遗传相关性（genetic correlation）：衡量两种性状是否共享遗传基础。

---
# 2. 系统及环境要求、安装配置及参考文件下载

## 2.1 系统及环境要求

`系统要求:`**Ubuntu-20.04** 

`环境要求:`**Python 3.10.18**

## 2.2 安装配置
> `源代码`: [ldsc](https://github.com/belowlab/ldsc/tree/2-to-3) \
> `压缩安装包`: [压缩安装包](https://pan.baidu.com/s/1NWSRjvT55CXR5QQPYQgjFA?pwd=4xzw) 

```bash
unzip ldsc.zip
cd 
mv -f ~/ldsc/ .
cd ldsc
conda env create --file environment.yml
conda activate ldsc
./ldsc.py -h
./munge_sumstats.py -h
```
## 2.3 参考文件下载
> `eur_w_ld_chr`: [eur_w_ld_chr](https://pan.baidu.com/s/1-OsjlnZAZ4Mh5cCpaqlWug?pwd=ge5v) \
> `w_hm3.snplist`: [w_hm3.snplist](https://pan.baidu.com/s/1Bx6Eh26jcEUyrHTlsBtQ0A?pwd=jzn8) 
---
# 3. 常规使用方法及数据解读
## 3.1
---
