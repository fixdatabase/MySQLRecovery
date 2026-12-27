# MySQLRecovery

[English](README.md) · **简体中文** · [产品官网](https://www.fixdatabase.com/product/9) · [获取软件](mailto:fixdatabase@163.com?subject=MySQLRecovery)

**MySQL / MariaDB 数据恢复**

实例无法启动、表被误删或重建后，MySQLRecovery 可从 InnoDB 表空间提取可读记录，也支持分析 MyISAM、CSV 表、受损的 Navicat 备份和磁盘镜像中的页面碎片。

**产品资料列出的适用版本**　MariaDB 10.x、11.x、12.x · MySQL 4.x、5.0、5.1、5.5、5.6、5.7、8.0、8.4、9.x、26.x

## 按现有材料选择恢复路径

保留原件，在副本上操作。先列出需要恢复的表和时间范围，再检查可用材料。

| 现场情况 | 检查步骤 |
| --- | --- |
| 只有 .ibd 文件 | 对照原表定义检查可读页，先核对字段类型，再把提取的记录导入测试库。 |
| 误删或误更新 | 确定误操作时间，核对全量备份与后续 binlog 是否覆盖该时段。 |
| 重建了同名表 | 分别保留各节点镜像，先辨认原表空间和索引 ID，再按表合并各节点结果。 |

## 怎么区分同名新表和原表

重建表后，即使列名和类型完全相同，数据也可能存放在不同的表空间。归集碎片前，先比对表对象标识、表空间标识和页面结构。逐批记录数据来源节点，便于从另一节点补查首节点已被覆盖的记录。

单机故障可先检查 `ibdata1` 和现存 `.ibd` 文件副本。若误还原旧备份覆盖了近期数据，核对全量备份时间及后续 binlog 的连续性。若 Navicat Premium 或 Navicat for MySQL 备份无法正常还原，可单独检查备份中仍可读取的记录。

## 软件界面

![MySQL 8.0.32 磁盘镜像扫描。列表显示扇区范围、空间 ID、索引 ID 和碎片大小。](public-MySQLRecovery-01-PageScan.png)

MySQL 8.0.32 磁盘镜像扫描。列表显示扇区范围、空间 ID、索引 ID 和碎片大小。

## 项目实例

MariaDB 10.6.8 三节点多主集群误删数据库后，现场重建了同名表。工程师在首节点扫描约 3.8 TB，提取约 260 GB 文件块，再把两个节点的记录按表合并到测试库，由客户远程核对。260 GB 是首节点提取的文件块大小，交付范围以核验后的业务记录为准。

[查看详细记录](https://www.fixdatabase.com/news/89)

## 同名新表能用来定位原表吗？

新表元数据可能指向另一个表空间。请保留原建表语句及各节点镜像，后续写入可能覆盖旧页。

## 软件获取与技术支持

本仓库提供产品文档。获取软件或咨询恢复方案，请发邮件至 [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=MySQLRecovery)，说明数据库版本、故障时间、存储引擎、节点数量和故障后的写入情况。报错信息请先脱敏，勿在公开讨论中上传数据库文件、账号凭据或客户数据。

---

[微信公众号原文](https://mp.weixin.qq.com/s?__biz=MzY5NjU1NjM3Ng==&mid=2247483721&idx=1&sn=4938ef9a1f58a3ef21b7241dec95ac56&chksm=f46a4f7ec31dc6684fba3a22c1f5765eef1a7540f8e64334fb202b7ac0bc6b19c9f637d38bfa#rd) · 2026-12-23 · [技术指南](https://github.com/fixdatabase/database-recovery-guide/blob/main/README.zh-CN.md) · [客户案例](https://github.com/fixdatabase/database-recovery-cases/blob/main/README.zh-CN.md)
