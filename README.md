# MySQLRecovery

**English** · [简体中文](README.zh-CN.md) · [Product page](https://www.fixdatabase.com/product/9) · [Get the software](mailto:fixdatabase@163.com?subject=MySQLRecovery)

**MySQL / MariaDB data recovery**

Recover rows from InnoDB tablespaces when an instance cannot start or a table has been dropped. MySQLRecovery can also examine MyISAM and CSV tables, damaged Navicat backups and fragments from disk images.

**Versions listed by FixDatabase**　MariaDB 10.x, 11.x, 12.x · MySQL 4.x, 5.0, 5.1, 5.5, 5.6, 5.7, 8.0, 8.4, 9.x, 26.x

## Choose a recovery path

Preserve the originals and work on copies. Identify the tables and time range you need before extracting rows.

| Situation | What to check |
| --- | --- |
| Only an .ibd file remains | Compare the original table definition with readable pages. Check column types before importing recovered rows into a test database. |
| The wrong rows were deleted | Identify the time of the change and check whether the full backup and subsequent binlogs cover it. |
| A table was recreated | Keep images from each node. Match the original tablespace and index IDs before merging results by table. |

## How to distinguish two tables with the same name

After a table is recreated, its columns can match the original even though the storage has changed. Compare object IDs, tablespace IDs and page structure before grouping fragments. Keep the source node for every set of rows so that a second node can fill gaps left by writes on the first.

For a single server, start with copies of `ibdata1` and any remaining `.ibd` files. If an old backup was restored over newer data, check the full backup time and the subsequent binlog sequence. If a Navicat Premium or Navicat for MySQL backup fails to restore, the team can inspect it for readable records.

## Inside the tool

![MySQL 8.0.32 disk image scan. The grid lists sector ranges, space IDs, index IDs and fragment sizes.](public-MySQLRecovery-01-PageScan.png)

MySQL 8.0.32 disk image scan. The grid lists sector ranges, space IDs, index IDs and fragment sizes.

## From a recovery project

On a three-node MariaDB 10.6.8 cluster, a database was dropped and tables were recreated under the same names. Engineers scanned about 3.8 TB on the first node and extracted about 260 GB of fragments. They merged records from two nodes in a test database for customer review. The fragment size measures input to analysis, not the final delivery.

[Read the project details](https://www.fixdatabase.com/news/89)

## Can a new table with the same name identify the deleted one?

Its metadata may refer to a different tablespace. Preserve the original DDL and all node images. Further writes can overwrite the old pages.

## Software access and support

This repository contains product documentation. For software access or a recovery assessment, email [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=MySQLRecovery) with the database version, incident time, storage engine, node count and writes after the incident. Include only redacted error messages. Keep database files, credentials and customer data out of public issues.

---

[Original WeChat article in Chinese](https://mp.weixin.qq.com/s?__biz=MzY5NjU1NjM3Ng==&mid=2247483721&idx=1&sn=4938ef9a1f58a3ef21b7241dec95ac56&chksm=f46a4f7ec31dc6684fba3a22c1f5765eef1a7540f8e64334fb202b7ac0bc6b19c9f637d38bfa#rd) · 2026-12-23 · [Recovery guides](https://github.com/fixdatabase/database-recovery-guide) · [Case studies](https://github.com/fixdatabase/database-recovery-cases)
