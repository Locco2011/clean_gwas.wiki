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

> `参考文章1`[Probabilistic fine-mapping of transcriptome-wide association studies](https://pubmed.ncbi.nlm.nih.gov/30926970/) 

> `参考文章2`[Multi-ancestry fine-mapping improves precision to identify causal genes in transcriptome-wide association studies](https://pubmed.ncbi.nlm.nih.gov/35931050/) 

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