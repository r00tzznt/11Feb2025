# Báo cáo xây dựng mô hình hệ thống MISP

> 11Feb2025 - Dự án Webshell-Hash-Filter

## [1]. Dựng hệ thống bao gồm MISP SERVER + DataBase SERVER

![alt text](image.png)

Mô hình hệ thống:

- Cài đặt ứng dụng MISP ở máy chủ Ubuntu server 24.04
- Lưu database ở NAS riêng.

Các object của data được lưu trên MISP dưới dạng:

- Event: Là tên các công ty tướng ứng với dự án thực hiện hunting.

- Attribute: Mỗi 1 attribute tương ứng là hash của file sạch được lưu ở NAS.

## [2]. Xác định DATA STRUCT sử dụng cần thiết đối với quá trình filter

Data struct cần thiết đối với quá trình filter:

- hash
- tên case
- thời gian / đợt (T5/2025 21/15)
- hunter / rev

Table "Event" struct:

```bash
MariaDB [misp]> SELECT * FROM events;
+----+--------+------------+----------------------+---------+--------------------------------------+-----------+----------+-----------------+---------+------------+--------------+------------------+---------------------+--------+-----------------+-------------------+--------------------+---------------------+--------------+-----------+
| id | org_id | date       | info                 | user_id | uuid                                 | published | analysis | attribute_count | orgc_id | timestamp  | distribution | sharing_group_id | proposal_email_lock | locked | threat_level_id | publish_timestamp | sighting_timestamp | disable_correlation | extends_uuid | protected |
+----+--------+------------+----------------------+---------+--------------------------------------+-----------+----------+-----------------+---------+------------+--------------+------------------+---------------------+--------+-----------------+-------------------+--------------------+---------------------+--------------+-----------+
|  1 |      1 | 2025-02-05 | Whitelist - CompanyA |       1 | 6ef7a0df-76ec-4bb9-a3c3-4870790897b2 |         0 |        0 |               3 |       1 | 1738747558 |            1 |                0 |                   0 |      0 |               4 |                 0 |                  0 |                   0 |              |      NULL |
|  2 |      1 | 2025-02-05 | Whitelist - CompanyB |       1 | fd53ccbc-e409-43bf-ba5f-7878bb1dcf5a |         0 |        0 |               4 |       1 | 1738747682 |            1 |                0 |                   0 |      0 |               4 |                 0 |                  0 |                   0 |              |      NULL |
+----+--------+------------+----------------------+---------+--------------------------------------+-----------+----------+-----------------+---------+------------+--------------+------------------+---------------------+--------+-----------------+-------------------+--------------------+---------------------+--------------+-----------+
```

```bash
struct Events{
    id
    org_id
    date
    info
    user_id
    uuid
    published
    analysis
    attribute_count
    orgc_id
    timestamp
    distribution
    sharing_group_id
    proposal_email_lock
    locked
    threat_level_id
    publish_timestamp
    sighting_timestamp
    disable_correlation
    extends_uuid
    protected_event
};
```

![alt text](image-1.png)

Table "Attribute" struct:

```bash
MariaDB [misp]> SELECT * FROM attributes;
+----+----------+-----------+-----------------+------------------+------+----------------------------------+--------+--------+--------------------------------------+------------+--------------+------------------+---------+---------+---------------------+------------------+------------------+
| id | event_id | object_id | object_relation | category         | type | value1                           | value2 | to_ids | uuid                                 | timestamp  | distribution | sharing_group_id | comment | deleted | disable_correlation | first_seen       | last_seen        |
+----+----------+-----------+-----------------+------------------+------+----------------------------------+--------+--------+--------------------------------------+------------+--------------+------------------+---------+---------+---------------------+------------------+------------------+
|  1 |        1 |         0 | NULL            | Payload delivery | md5  | f20eee867aaabdb7351f06e3d86a60da |        |      0 | ebd3cfea-e68b-4c71-a71b-6393f259629f | 1738745200 |            5 |                0 |         |       0 |                   0 | 1738713600000000 | 1738713600000000 |
|  2 |        1 |         0 | NULL            | Payload delivery | md5  | f2192c0d2fc073b109df333e633a0773 |        |      0 | 1e300d74-d37d-4724-b25b-23944aadebcd | 1738747526 |            5 |                0 |         |       0 |                   0 | 1738713600000000 | 1738713600000000 |
|  3 |        1 |         0 | NULL            | Payload delivery | md5  | f22bc4039987f8fc6acfc9f624e0a588 |        |      0 | 1dd8e3d1-10c5-4e6a-a6cd-dd58440cb7c2 | 1738747558 |            5 |                0 |         |       0 |                   0 | 1738713600000000 | 1738713600000000 |
|  4 |        2 |         0 | NULL            | Payload delivery | md5  | f235db7862a2efd4b3d3254c6f56b193 |        |      0 | 0ab33770-0076-472e-8bd5-d062c263c1e3 | 1738747629 |            5 |                0 |         |       0 |                   0 | 1738713600000000 | 1738713600000000 |
|  5 |        2 |         0 | NULL            | Payload delivery | md5  | f2457fd7b47c836173a5cfb52885643c |        |      0 | f644f98c-0024-4665-aa59-8b60eebc84c7 | 1738747649 |            5 |                0 |         |       0 |                   0 | 1738713600000000 | 1738713600000000 |
|  6 |        2 |         0 | NULL            | Payload delivery | md5  | f25f06957311294905822fa992a321cb |        |      0 | 2a454b99-7b2a-4550-8f86-df13ad387b68 | 1738747666 |            5 |                0 |         |       0 |                   0 | 1738713600000000 | 1738713600000000 |
|  7 |        2 |         0 | NULL            | Payload delivery | md5  | f2609f68928b41d64e5a6a69f0efb9fb |        |      0 | 5b2b83ec-7c80-4765-8c74-bb587507d659 | 1738747682 |            5 |                0 |         |       0 |                   0 | 1738713600000000 | 1738713600000000 |
+----+----------+-----------+-----------------+------------------+------+----------------------------------+--------+--------+--------------------------------------+------------+--------------+------------------+---------+---------+---------------------+------------------+------------------+
```

```bash
struct Attribute{
    id
    event_id
    object_id
    object_relation
    category
    type
    value1
    value2
    to_ids
    uuid
    timestamp
    distribution
    sharing_group_id
    comment
    deleted
    disable_correlation
    first_seen
    last_seen
};
```

![alt text](image-2.png)
