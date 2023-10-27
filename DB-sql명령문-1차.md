CREATE TABLE `MEMBER` (
    `member_no` INT AUTO_INCREMENT PRIMARY KEY,
    `member_id` VARCHAR(20) NOT NULL,
    `member_pw` VARCHAR(100) NOT NULL,
    `member_nickname` VARCHAR(45) NOT NULL,
    `member_name` VARCHAR(45) NOT NULL,
    `member_email` VARCHAR(45) NOT NULL,
    `member_gender` CHAR(1) NOT NULL,
    `member_birthday` DATE NOT NULL,
    `enroll_date` DATETIME DEFAULT NOW() NOT NULL,
    `member_status` VARCHAR(2) DEFAULT 'Y' NOT NULL,
    `member_phonenumber` INT NOT NULL,
    `tutor_school_authorize` VARCHAR(2) DEFAULT 'Y' NOT NULL,
    `tutor_midleschool` VARCHAR(45) NULL,
    `tutor_highschool` VARCHAR(45) NULL,
    `tutor_uni` VARCHAR(45) NULL,
    `tutor_uni_is_enrolled` CHAR(1) NULL,
    `tutor_major` VARCHAR(45) NULL,
    `tutor_major_num` INT NULL,
    `tutor_authorize` VARCHAR(45) NULL,
    `Key` VARCHAR(10) DEFAULT '1' NOT NULL
);

CREATE TABLE `POST` (
    `post_num` INT NOT NULL AUTO_INCREMENT,
    `post_writer` INT NOT NULL,
    `category_code` CHAR(1) NOT NULL,
    `post_title` VARCHAR(45) NOT NULL,
    `post_content` LONGTEXT NOT NULL,
    `post_regist_date` DATETIME NOT NULL,
    `post_update_date` DATETIME NULL,
    `post_delete_date` DATETIME NULL,
    `post_is_deleted` CHAR(1) NOT NULL,
    `post_count` INT NOT NULL,
    `post_reported_count` INT NULL,
    PRIMARY KEY (`post_num`)
);

CREATE TABLE `CLASS_INFORMATION` (
    `member_no` INT NOT NULL,
    `subject_code` INT NOT NULL,
    `info_classname` VARCHAR(45) NOT NULL,
    `info_cost` VARCHAR(45) NOT NULL,
    `info_content` LONGTEXT NULL,
    `style_code` VARCHAR(10) NULL
);

CREATE TABLE `MEMBER_ROLE` (
    `member_role_code` INT AUTO_INCREMENT,
    `authority_num` INT,
    `member_no` INT,
    PRIMARY KEY (`member_role_code`),
    FOREIGN KEY (`authority_num`) REFERENCES `AUTHORITY` (`authority_num`),
    FOREIGN KEY (`member_no`) REFERENCES `MEMBER` (`member_no`)
);

CREATE TABLE `AUTHORITY` (
    `authority_num` INT AUTO_INCREMENT PRIMARY KEY,
    `authority_name` VARCHAR(45) NOT NULL,
    `authority_desc` VARCHAR(4000) NOT NULL
);

CREATE TABLE `TUTOR_CERTIFICATION` (
    `file_id` INT NOT NULL,
    `file_name` VARCHAR(100) NOT NULL,
    `file_regist_datetime` DATETIME NOT NULL,
    `file_information` VARCHAR(45) NOT NULL,
    `file_locate` VARCHAR(45) NOT NULL,
    `member_num` INT NOT NULL
);

CREATE TABLE `COMMENT` (
    `comment_id` INT NOT NULL,
    `comment_content` MEDIUMTEXT NOT NULL,
    `comment_regist_time` DATETIME NOT NULL,
    `comment_update` DATETIME NULL,
    `comment_delete` DATETIME NULL,
    `comment_report_cumulated_num` INT NOT NULL,
    `post_num` INT NOT NULL,
    `member_no` INT NOT NULL
);

CREATE TABLE `BOARD_CATEGORY` (
    `category_code` CHAR(1) NOT NULL,
    `category_name` VARCHAR(20) NOT NULL
);

CREATE TABLE `CLASS_STYLE_CATEGORY` (
    `style_code` VARCHAR(10) NOT NULL,
    `style_name` VARCHAR(45) NOT NULL
);

CREATE TABLE `SUBJECT_MAINCATEGORY` (
    `subject_code` VARCHAR(10) NOT NULL,
    `subject_name` VARCHAR(45) NOT NULL
);

CREATE TABLE `Region` (
    `main_region_code` VARCHAR(10) NOT NULL,
    `main_region_name` VARCHAR(10) NOT NULL
);

CREATE TABLE `SUBJECT_SUBCATEGORY` (
    `sub_category_key` VARCHAR(10) NOT NULL,
    `sub_category_field` VARCHAR(45) NOT NULL,
    `subject_code` VARCHAR(10) NOT NULL
);

CREATE TABLE `Region_Detail` (
    `sub_region_code` VARCHAR(10) NOT NULL,
    `main_region_code` VARCHAR(10) NOT NULL,
    `sub_region_name` VARCHAR(10) NULL
);

CREATE TABLE `Prefer_region` (
    `prefer_region_key` VARCHAR(10) NOT NULL,
    `region_code` VARCHAR(10) NOT NULL,
    `authority_num` INT NOT NULL,
    `member_no` INT NOT NULL
);

CREATE TABLE `BOARD_ATTACHED_FILE` (
    `file_id` INT NOT NULL,
    `file_name` VARCHAR(100) NOT NULL,
    `file_regist_datetime` DATETIME NOT NULL,
    `file_information` VARCHAR(100) NOT NULL,
    `file_locate` VARCHAR(100) NOT NULL,
    `post_num` INT NOT NULL
);

CREATE TABLE `ACCEPTEDTYPE_CATEGORY` (
	`Key`	CHAR(10)	NOT NULL,
	`Field`	VARCHAR(10)	NOT NULL
);

ALTER TABLE `MEMBER` ADD CONSTRAINT `PK_MEMBER` PRIMARY KEY (
	`member_no`
);

ALTER TABLE `POST` ADD CONSTRAINT `PK_POST` PRIMARY KEY (
	`post_num`
);

ALTER TABLE `CLASS_INFORMATION` ADD CONSTRAINT `PK_CLASS_INFORMATION` PRIMARY KEY (
	`member_no`,
	`subject_code`
);

ALTER TABLE `MEMBER_ROLE` ADD CONSTRAINT `PK_MEMBER_ROLE` PRIMARY KEY (
	`member_role_code`,
	`authority_num`,
	`member_no`
);

ALTER TABLE `AUTHORITY` ADD CONSTRAINT `PK_AUTHORITY` PRIMARY KEY (
	`authority_num`
);

ALTER TABLE `TUTOR_CERTIFICATION` ADD CONSTRAINT `PK_TUTOR_CERTIFICATION` PRIMARY KEY (
	`file_id`
);

ALTER TABLE `COMMENT` ADD CONSTRAINT `PK_COMMENT` PRIMARY KEY (
	`commnet_id`
);

ALTER TABLE `BOARD_CATEGORY` ADD CONSTRAINT `PK_BOARD_CATEGORY` PRIMARY KEY (
	`category_code`
);

ALTER TABLE `CLASS_STYLE_CATEGORY` ADD CONSTRAINT `PK_CLASS_STYLE_CATEGORY` PRIMARY KEY (
	`style_code`
);

ALTER TABLE `SUBJECT_MAINCATEGORY` ADD CONSTRAINT `PK_SUBJECT_MAINCATEGORY` PRIMARY KEY (
	`subject_code`
);

ALTER TABLE `Region` ADD CONSTRAINT `PK_REGION` PRIMARY KEY (
	`main_region_code`
);

ALTER TABLE `SUBJECT_SUBCATEGORY` ADD CONSTRAINT `PK_SUBJECT_SUBCATEGORY` PRIMARY KEY (
	`Key`
);

ALTER TABLE `Region_Detail` ADD CONSTRAINT `PK_REGION_DETAIL` PRIMARY KEY (
	`sub_region_code`,
	`main_region_code`
);

ALTER TABLE `Prefer_region` ADD CONSTRAINT `PK_PREFER_REGION` PRIMARY KEY (
	`Key`,
	`region_code`,
	`authority_num`,
	`member_no`
);

ALTER TABLE `BOARD_ATTACHED_FILE` ADD CONSTRAINT `PK_BOARD_ATTACHED_FILE` PRIMARY KEY (
	`file_id`
);

ALTER TABLE `ACCEPTEDTYPE_CATEGORY` ADD CONSTRAINT `PK_ACCEPTEDTYPE_CATEGORY` PRIMARY KEY (
	`Key`
);

ALTER TABLE `CLASS_INFORMATION` ADD CONSTRAINT `FK_MEMBER_TO_CLASS_INFORMATION_1` FOREIGN KEY (
	`member_no`
)
REFERENCES `MEMBER` (
	`member_no`
);

ALTER TABLE `CLASS_INFORMATION` ADD CONSTRAINT `FK_SUBJECT_MAINCATEGORY_TO_CLASS_INFORMATION_1` FOREIGN KEY (
	`subject_code`
)
REFERENCES `SUBJECT_MAINCATEGORY` (
	`subject_code`
);

ALTER TABLE `MEMBER_ROLE` ADD CONSTRAINT `FK_AUTHORITY_TO_MEMBER_ROLE_1` FOREIGN KEY (
	`authority_num`
)
REFERENCES `AUTHORITY` (
	`authority_num`
);

ALTER TABLE `MEMBER_ROLE` ADD CONSTRAINT `FK_MEMBER_TO_MEMBER_ROLE_1` FOREIGN KEY (
	`member_no`
)
REFERENCES `MEMBER` (
	`member_no`
);

ALTER TABLE `Region_Detail` ADD CONSTRAINT `FK_Region_TO_Region_Detail_1` FOREIGN KEY (
	`main_region_code`
)
REFERENCES `Region` (
	`main_region_code`
);

ALTER TABLE `Prefer_region` ADD CONSTRAINT `FK_Region_Detail_TO_Prefer_region_1` FOREIGN KEY (
	`Key`
)
REFERENCES `Region_Detail` (
	`sub_region_code`
);

ALTER TABLE `Prefer_region` ADD CONSTRAINT `FK_Region_Detail_TO_Prefer_region_2` FOREIGN KEY (
	`region_code`
)
REFERENCES `Region_Detail` (
	`main_region_code`
);

ALTER TABLE `Prefer_region` ADD CONSTRAINT `FK_MEMBER_ROLE_TO_Prefer_region_1` FOREIGN KEY (
	`authority_num`
)
REFERENCES `MEMBER_ROLE` (
	`authority_num`
);

ALTER TABLE `Prefer_region` ADD CONSTRAINT `FK_MEMBER_ROLE_TO_Prefer_region_2` FOREIGN KEY (
	`member_no`
)
REFERENCES `MEMBER_ROLE` (
	`member_no`
);
INSERT INTO MEMBER (member_id, member_pw, member_nickname, member_name, member_email, member_gender, member_birthday, member_phonenumber)
VALUES ('admin','$2a$12$OoovdT4FMf7vszMob7SeiODn7HNJHNZDr6BJhSZ5XaLqs/IFyYckS', 'admin', '관리자', 'admin@email.com', 'M', '19980603', '01046636526');
INSERT INTO MEMBER (member_id, member_pw, member_nickname, member_name, member_email, member_gender, member_birthday, member_phonenumber)
VALUES ('user01','$2a$12$OoovdT4FMf7vszMob7SeiODn7HNJHNZDr6BJhSZ5XaLqs/IFyYckS', 'hong','홍길동', 'hong@email.com', 'M', '20040101', '01012345678');
INSERT INTO AUTHORITY (authority_name, authority_desc) VALUES ('ROLE_ADMIN','관리자');
INSERT INTO AUTHORITY (authority_name, authority_desc) VALUES ('ROLE_TUTEE','튜티');
INSERT INTO AUTHORITY (authority_name, authority_desc) VALUES ('ROLE_TUTOR','튜터');
INSERT INTO AUTHORITY (authority_name, authority_desc) VALUES ('ROLE_BOTH','튜티&튜터');
INSERT INTO MEMBER_ROLE (member_no, authority_num) VALUES (1,1);
INSERT INTO MEMBER_ROLE (member_no, authority_num) VALUES (1,2);
INSERT INTO ACCEPTEDTYPE_CATEGORY(`Key`, Field) VALUES (1, '정시');
INSERT INTO ACCEPTEDTYPE_CATEGORY(`Key`, Field) VALUES (2, '수시-학종');
INSERT INTO ACCEPTEDTYPE_CATEGORY(`Key`, Field) VALUES (3, '수시-교과');
INSERT INTO ACCEPTEDTYPE_CATEGORY(`Key`, Field) VALUES (4, '논술');
INSERT INTO ACCEPTEDTYPE_CATEGORY(`Key`, Field) VALUES (5, '적성');
