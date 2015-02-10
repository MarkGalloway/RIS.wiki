



-- ---
-- Globals
-- ---

-- SET SQL_MODE="NO_AUTO_VALUE_ON_ZERO";
-- SET FOREIGN_KEY_CHECKS=0;

-- ---
-- Table 'users'
-- 
-- ---

DROP TABLE IF EXISTS `users`;
		
CREATE TABLE `users` (
  `user_name` VARCHAR(24) NULL DEFAULT NULL,
  `password` VARCHAR(24) NULL DEFAULT NULL,
  `class` CHAR(1) NULL DEFAULT NULL,
  `person_id` INTEGER NULL DEFAULT NULL,
  `date_registered` DATE NULL DEFAULT NULL,
  PRIMARY KEY (`user_name`)
);

-- ---
-- Table 'persons'
-- 
-- ---

DROP TABLE IF EXISTS `persons`;
		
CREATE TABLE `persons` (
  `person_id` INTEGER NULL DEFAULT NULL,
  `first_name` VARCHAR(24) NULL DEFAULT NULL,
  `last_name` VARCHAR(24) NULL DEFAULT NULL,
  `address` VARCHAR(128) NULL DEFAULT NULL,
  `email` VARCHAR(128) NOT NULL DEFAULT 'NULL',
  `phone` CHAR(10) NULL DEFAULT NULL,
  PRIMARY KEY (`person_id`)
);

-- ---
-- Table 'family_doctor'
-- 
-- ---

DROP TABLE IF EXISTS `family_doctor`;
		
CREATE TABLE `family_doctor` (
  `doctor_id` INTEGER NOT NULL DEFAULT NULL,
  `patient_id` INTEGER NOT NULL DEFAULT NULL,
  PRIMARY KEY (`doctor_id`, `patient_id`)
);

-- ---
-- Table 'radiology_record'
-- 
-- ---

DROP TABLE IF EXISTS `radiology_record`;
		
CREATE TABLE `radiology_record` (
  `record_id` INTEGER NULL AUTO_INCREMENT DEFAULT NULL,
  `patient_id` INTEGER NULL DEFAULT NULL,
  `doctor_id` INTEGER NULL DEFAULT NULL,
  `radiologist_id` INTEGER NULL DEFAULT NULL,
  `test_type` VARCHAR(24) NULL DEFAULT NULL,
  `prescribing_date` DATE NULL DEFAULT NULL,
  `test_date` DATE NULL DEFAULT NULL,
  `diagnosis` VARCHAR(128) NULL DEFAULT NULL,
  `description` VARCHAR(1024) NULL DEFAULT NULL,
  PRIMARY KEY (`record_id`)
);

-- ---
-- Table 'pacs_images'
-- 
-- ---

DROP TABLE IF EXISTS `pacs_images`;
		
CREATE TABLE `pacs_images` (
  `record_id` INTEGER NULL AUTO_INCREMENT DEFAULT NULL,
  `image_id` INTEGER NULL DEFAULT NULL,
  `thumbnail` BLOB NULL DEFAULT NULL,
  `regular_size` BLOB NULL DEFAULT NULL,
  `full_size` BLOB NULL DEFAULT NULL,
  PRIMARY KEY (`record_id`, `image_id`)
);

-- ---
-- Foreign Keys 
-- ---

ALTER TABLE `persons` ADD FOREIGN KEY (person_id) REFERENCES `users` (`person_id`);
ALTER TABLE `persons` ADD FOREIGN KEY (person_id) REFERENCES `family_doctor` (`doctor_id`);
ALTER TABLE `persons` ADD FOREIGN KEY (person_id) REFERENCES `family_doctor` (`patient_id`);
ALTER TABLE `radiology_record` ADD FOREIGN KEY (record_id) REFERENCES `pacs_images` (`image_id`);
ALTER TABLE `radiology_record` ADD FOREIGN KEY (patient_id) REFERENCES `persons` (`person_id`);
ALTER TABLE `radiology_record` ADD FOREIGN KEY (doctor_id) REFERENCES `persons` (`person_id`);
ALTER TABLE `radiology_record` ADD FOREIGN KEY (radiologist_id) REFERENCES `persons` (`person_id`);

-- ---
-- Table Properties
-- ---

-- ALTER TABLE `users` ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
-- ALTER TABLE `persons` ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
-- ALTER TABLE `family_doctor` ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
-- ALTER TABLE `radiology_record` ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
-- ALTER TABLE `pacs_images` ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- ---
-- Test Data
-- ---

-- INSERT INTO `users` (`user_name`,`password`,`class`,`person_id`,`date_registered`) VALUES
-- ('','','','','');
-- INSERT INTO `persons` (`person_id`,`first_name`,`last_name`,`address`,`email`,`phone`) VALUES
-- ('','','','','','');
-- INSERT INTO `family_doctor` (`doctor_id`,`patient_id`) VALUES
-- ('','');
-- INSERT INTO `radiology_record` (`record_id`,`patient_id`,`doctor_id`,`radiologist_id`,`test_type`,`prescribing_date`,`test_date`,`diagnosis`,`description`) VALUES
-- ('','','','','','','','','');
-- INSERT INTO `pacs_images` (`record_id`,`image_id`,`thumbnail`,`regular_size`,`full_size`) VALUES
-- ('','','','','');
