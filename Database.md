# 概要

データベースに関する情報

## テーブル

## users

| field             | type         | null | key | default | extra | comment |
| ----------        | ------------ | ---- | --- | ------- | ----- | ------- |
| id                | INT(11)      | NO   | PRI | -       | -     | -       |
| name              | VARCHAR(255) | NO   | MUL | NULL    | -     | -       |
| email             | VARCHAR(255) | NO   | MUL | NULL    | -     | -       |
| email_verified_at | TIMESTAMP    | YES  | -   | NULL    | -     | -       |
| password          | VARCHAR(255) | NO   | -   | NULL    | -     | -       |
| thumbnail         | VARCHAR(255) | NO   | -   | NULL    | -     | -       |
| remember_token    | VARCHAR(100) | YES  | -   | NULL    | -     | -       |
| permission        | TINYINT(1)   | NO   | -   | NULL    | -     | -       |
| created_at        | DATETIME     | YES  | -   | NULL    | -     | -       |
| updated_at        | DATETIME     | YES  | -   | NULL    | -     | -       |
| deleted_at | DATETIME     | YES  | -   | NULL    | -     | |

## user_nortifications(Phase2以降)

| field       | type         | null | key | default | extra | comment |
| ----------  | ------------ | ---- | --- | ------- | ----- | ------- |
| id          | INT(11)      | NO   | PRI | -       | -     | |
| user_id     | INT(11)      | NO   | MUL | 0       | -     | |
| post        | INT(11)      | NO   | -   | 0       | -     | |
| mention     | INT(11)      | NO   | -   | 0       | -     | |
| star        | INT(11)      | NO   | -   | 0       | -     | |
| created_at  | DATETIME     | YES  | -   | NULL    | -     | |
| updated_at  | DATETIME     | YES  | -   | NULL    | -     | |
| deleted_at | DATETIME     | YES  | -   | NULL    | -     | |

## teams(Phase2以降)

| Field      | Type         | Null | Key | Default | Extra | Comment |
| ---------- | ------------ | ---- | --- | ------- | ----- | ------- |
| id         | INT(11)      | NO   | PRI | -       | -     | |
| name       | VARCHAR(255) | NO   | -   | NULL    | -     | |
| created_at | DATETIME     | YES  | -   | NULL    | -     | |
| updated_at | DATETIME     | YES  | -   | NULL    | -     | |
| deleted_at | DATETIME     | YES  | -   | NULL    | -     | |

## team_users(Phase2以降)

| Field      | Type         | Null | Key | Default | Extra | Comment |
| ---------- | ------------ | ---- | --- | ------- | ----- | ------- |
| id         | INT(11)      | NO   | PRI | -       | -     | |
| team_id    | INT(11)      | NO   | MUL | -       | -     | |
| user_id    | INT(11)      | NO   | MUL | -       | -     | |
| status     | INT(11)      | NO   | MUL | -       | -     | |
| created_at | DATETIME     | YES  | -   | NULL    | -     | |
| updated_at | DATETIME     | YES  | -   | NULL    | -     | |
| deleted_at | DATETIME     | YES  | -   | NULL    | -     | |

## pages

| Field      | Type         | Null | Key | Default | Extra | Comment |
| ---------- | ------------ | ---- | --- | ------- | ----- | ------- |
| id         | INT(11)      | NO   | PRI | -       | -     | |
| title      | VARCHAR(255) | NO   | -   | NULL    | -     | -       |
| body       | MIDIUMEXT    | YES  | -   | NULL    | -     | -       |
| user_id    | INT(11)      | NO   | MUL | -       | -     | |
| status     | TINYINT(1)   | NO   | MUL | -       | -     | |
| created_at | DATETIME     | YES  | -   | NULL    | -     | |
| updated_at | DATETIME     | YES  | -   | NULL    | -     | |
| deleted_at | DATETIME     | YES  | -   | NULL    | -     | |

## templates

| Field      | Type         | Null | Key | Default | Extra | Comment |
| ---------- | ------------ | ---- | --- | ------- | ----- | ------- |
| id         | INT(11)      | NO   | PRI | -       | -     | |
| title      | VARCHAR(128) | NO   | -   | -       | -     | |
| body       | MEDIUMTEXT   | NO   | -   | -       | -     | |
| created_at | DATETIME     | YES  | -   | NULL    | -     | |
| updated_at | DATETIME     | YES  | -   | NULL    | -     | |
| deleted_at | DATETIME     | YES  | -   | NULL    | -     | |

