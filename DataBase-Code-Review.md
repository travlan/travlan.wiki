![travlan_20191108_54_53](https://user-images.githubusercontent.com/35596687/68562881-ef026480-048e-11ea-9213-058d30d2b053.png)

```sql
-- member Table Create SQL
CREATE TABLE member
(
    `num`           INT            NOT NULL    AUTO_INCREMENT, 
    `grade`         CHAR(4)        NULL, 
    `created_date`  DATE           NOT NULL, 
    `id`            VARCHAR(16)    NOT NULL, 
    `password`      CHAR(256)      NOT NULL, 
    `nikname`       VARCHAR(16)    NOT NULL, 
    `email`         VARCHAR(30)    NOT NULL, 
    PRIMARY KEY (num)
);


-- member Table Create SQL
CREATE TABLE location
(
    `num`     INT        NOT NULL    AUTO_INCREMENT, 
    `region`  CHAR(6)    NULL, 
    PRIMARY KEY (num)
);


-- member Table Create SQL
CREATE TABLE post
(
    `num`         INT            NOT NULL    AUTO_INCREMENT, 
    `title`       VARCHAR(45)    NULL, 
    `content`     TEXT           NULL, 
    `region_num`  INT            NULL, 
    `season`      CHAR(1)        NULL, 
    `time`        CHAR(1)        NULL, 
    `cost`        CHAR(1)        NULL, 
    PRIMARY KEY (num)
);

ALTER TABLE post
    ADD CONSTRAINT FK_post_region_num_location_num FOREIGN KEY (region_num)
        REFERENCES location (num) ON DELETE RESTRICT ON UPDATE RESTRICT;


-- member Table Create SQL
CREATE TABLE member_info
(
    `num`         INT        NOT NULL, 
    `age`         CHAR(2)    NULL, 
    `type`        CHAR(3)    NULL, 
    `gender`      CHAR(1)    NULL, 
    `region_num`  INT        NULL, 
    PRIMARY KEY (num)
);

ALTER TABLE member_info
    ADD CONSTRAINT FK_member_info_region_num_location_num FOREIGN KEY (region_num)
        REFERENCES location (num) ON DELETE RESTRICT ON UPDATE RESTRICT;

ALTER TABLE member_info
    ADD CONSTRAINT FK_member_info_num_member_num FOREIGN KEY (num)
        REFERENCES member (num) ON DELETE RESTRICT ON UPDATE RESTRICT;


-- member Table Create SQL
CREATE TABLE comment
(
    `num`         INT            NOT NULL    AUTO_INCREMENT, 
    `post_num`    INT            NULL, 
    `title`       VARCHAR(45)    NULL, 
    `content`     MEDIUMTEXT     NULL, 
    `score`       CHAR(1)        NULL, 
    `member_num`  INT            NULL, 
    PRIMARY KEY (num)
);

ALTER TABLE comment
    ADD CONSTRAINT FK_comment_post_num_post_num FOREIGN KEY (post_num)
        REFERENCES post (num) ON DELETE RESTRICT ON UPDATE RESTRICT;

ALTER TABLE comment
    ADD CONSTRAINT FK_comment_member_num_member_num FOREIGN KEY (member_num)
        REFERENCES member (num) ON DELETE RESTRICT ON UPDATE RESTRICT;


-- member Table Create SQL
CREATE TABLE report
(
    `num`           INT           NOT NULL    AUTO_INCREMENT, 
    `content`       MEDIUMTEXT    NULL, 
    `created_date`  DATE          NULL, 
    `send_user`     INT           NULL, 
    `receive_user`  INT           NULL, 
    PRIMARY KEY (num)
);

ALTER TABLE report
    ADD CONSTRAINT FK_report_send_user_member_num FOREIGN KEY (send_user)
        REFERENCES member (num) ON DELETE RESTRICT ON UPDATE RESTRICT;

ALTER TABLE report
    ADD CONSTRAINT FK_report_receive_user_member_num FOREIGN KEY (receive_user)
        REFERENCES member (num) ON DELETE RESTRICT ON UPDATE RESTRICT;


-- member Table Create SQL
CREATE TABLE member_notify
(
    `num`           INT           NOT NULL    AUTO_INCREMENT, 
    `member_num`    INT           NULL, 
    `post_num`      INT           NULL, 
    `content`       MEDIUMTEXT    NULL, 
    `created_date`  DATE          NULL, 
    PRIMARY KEY (num)
);

ALTER TABLE member_notify
    ADD CONSTRAINT FK_member_notify_member_num_member_num FOREIGN KEY (member_num)
        REFERENCES member (num) ON DELETE RESTRICT ON UPDATE RESTRICT;

ALTER TABLE member_notify
    ADD CONSTRAINT FK_member_notify_post_num_post_num FOREIGN KEY (post_num)
        REFERENCES post (num) ON DELETE RESTRICT ON UPDATE RESTRICT;


-- member Table Create SQL
CREATE TABLE member_note
(
    `num`           INT           NOT NULL    AUTO_INCREMENT, 
    `send_user`     INT           NULL, 
    `revice_user`   INT           NULL, 
    `created_date`  DATE          NULL, 
    `content`       MEDIUMTEXT    NULL, 
    PRIMARY KEY (num)
);

ALTER TABLE member_note
    ADD CONSTRAINT FK_member_note_send_user_member_num FOREIGN KEY (send_user)
        REFERENCES member (num) ON DELETE RESTRICT ON UPDATE RESTRICT;

ALTER TABLE member_note
    ADD CONSTRAINT FK_member_note_revice_user_member_num FOREIGN KEY (revice_user)
        REFERENCES member (num) ON DELETE RESTRICT ON UPDATE RESTRICT;


-- member Table Create SQL
CREATE TABLE member_scrap
(
    `num`         INT            NOT NULL    AUTO_INCREMENT, 
    `member_num`  INT            NULL, 
    `post_num`    INT            NULL, 
    `memo`        VARCHAR(45)    NULL, 
    PRIMARY KEY (num)
);

ALTER TABLE member_scrap
    ADD CONSTRAINT FK_member_scrap_member_num_member_num FOREIGN KEY (member_num)
        REFERENCES member (num) ON DELETE RESTRICT ON UPDATE RESTRICT;

ALTER TABLE member_scrap
    ADD CONSTRAINT FK_member_scrap_post_num_post_num FOREIGN KEY (post_num)
        REFERENCES post (num) ON DELETE RESTRICT ON UPDATE RESTRICT;
```