La base de datos es creada por el backend, con los roles, las provincias y los tipos de skill siendo creados la primera vez y luego comentados. Haciendo un reverse engineer y forward engineer con MySQL Workbench este sería el script de creación, teniendo en cuenta que los AUTO_INCREMENT estarían por que la BBDD tiene datos ya cargados en ella, y que la opción Skip creation of FOREIGN KEYS no fue seleccionada, a diferencia de la opción Include model attached scripts que fue seleccionada:

-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
-- -----------------------------------------------------
-- Schema bbddportfolio
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema bbddportfolio
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `bbddportfolio` DEFAULT CHARACTER SET utf8 ;
USE `bbddportfolio` ;

-- -----------------------------------------------------
-- Table `bbddportfolio`.`provincia`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`provincia` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `provincename` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 26
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`persona`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`persona` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `aboutpersona` VARCHAR(1000) NOT NULL,
  `bannerpicture` VARCHAR(255) NULL DEFAULT NULL,
  `dateofbirth` DATE NOT NULL,
  `email` VARCHAR(255) NOT NULL,
  `name` VARCHAR(255) NOT NULL,
  `position` VARCHAR(255) NOT NULL,
  `profilepicture` VARCHAR(255) NULL DEFAULT NULL,
  `surname` VARCHAR(255) NOT NULL,
  `telephone` VARCHAR(255) NOT NULL,
  `title` VARCHAR(255) NOT NULL,
  `provincia_id` BIGINT NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  INDEX `FKkj4ju35bax6vocjokn2fn2ch0` (`provincia_id` ASC) VISIBLE,
  CONSTRAINT `FKkj4ju35bax6vocjokn2fn2ch0`
    FOREIGN KEY (`provincia_id`)
    REFERENCES `bbddportfolio`.`provincia` (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 2
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`educacion_estado`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`educacion_estado` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `educationstatus` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 4
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`educacion_tipo`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`educacion_tipo` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `educationtype` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 9
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`educacion`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`educacion` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `currenteducation` BIT(1) NULL DEFAULT NULL,
  `educationdescription` VARCHAR(1000) NOT NULL,
  `enddate` DATE NOT NULL,
  `logo` VARCHAR(255) NULL DEFAULT NULL,
  `schoolname` VARCHAR(255) NOT NULL,
  `startdate` DATE NOT NULL,
  `title` VARCHAR(255) NOT NULL,
  `educacion_estado_id` BIGINT NOT NULL,
  `educacion_tipo_id` BIGINT NOT NULL,
  `persona_id` BIGINT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `FKaf86wblh7kmqn5u8lj9y5q0rf` (`educacion_estado_id` ASC) VISIBLE,
  INDEX `FKat4hgt4y58qkxk3vjy9evglda` (`educacion_tipo_id` ASC) VISIBLE,
  INDEX `FK8co4tldnpfbl6l8oc06veg4jr` (`persona_id` ASC) VISIBLE,
  CONSTRAINT `FK8co4tldnpfbl6l8oc06veg4jr`
    FOREIGN KEY (`persona_id`)
    REFERENCES `bbddportfolio`.`persona` (`id`)
    ON DELETE CASCADE,
  CONSTRAINT `FKaf86wblh7kmqn5u8lj9y5q0rf`
    FOREIGN KEY (`educacion_estado_id`)
    REFERENCES `bbddportfolio`.`educacion_estado` (`id`),
  CONSTRAINT `FKat4hgt4y58qkxk3vjy9evglda`
    FOREIGN KEY (`educacion_tipo_id`)
    REFERENCES `bbddportfolio`.`educacion_tipo` (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 9
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`experiencia_laboral`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`experiencia_laboral` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `company` VARCHAR(255) NOT NULL,
  `currentjob` BIT(1) NULL DEFAULT NULL,
  `enddate` DATE NOT NULL,
  `logo` VARCHAR(255) NULL DEFAULT NULL,
  `position` VARCHAR(255) NOT NULL,
  `startdate` DATE NOT NULL,
  `workdescription` VARCHAR(1000) NOT NULL,
  `persona_id` BIGINT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `FKelaxbjobcjlgfl485oi1wqscv` (`persona_id` ASC) VISIBLE,
  CONSTRAINT `FKelaxbjobcjlgfl485oi1wqscv`
    FOREIGN KEY (`persona_id`)
    REFERENCES `bbddportfolio`.`persona` (`id`)
    ON DELETE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 3
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`usuario`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`usuario` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `email` VARCHAR(255) NULL DEFAULT NULL,
  `nombre` VARCHAR(255) NULL DEFAULT NULL,
  `password` VARCHAR(255) NULL DEFAULT NULL,
  `username` VARCHAR(255) NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `UK_5171l57faosmj8myawaucatdw` (`email` ASC) VISIBLE,
  UNIQUE INDEX `UK_863n1y3x0jalatoir4325ehal` (`username` ASC) VISIBLE)
ENGINE = InnoDB
AUTO_INCREMENT = 2
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`persona_usuario`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`persona_usuario` (
  `usuario_id` INT NULL DEFAULT NULL,
  `persona_id` BIGINT NOT NULL,
  PRIMARY KEY (`persona_id`),
  INDEX `FK5syisak44nioehndpjytiqihn` (`usuario_id` ASC) VISIBLE,
  CONSTRAINT `FK5syisak44nioehndpjytiqihn`
    FOREIGN KEY (`usuario_id`)
    REFERENCES `bbddportfolio`.`usuario` (`id`),
  CONSTRAINT `FKrpoi64nmqmq7ofuoejxt4lykr`
    FOREIGN KEY (`persona_id`)
    REFERENCES `bbddportfolio`.`persona` (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`proyecto`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`proyecto` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `creationdate` DATE NOT NULL,
  `image1` VARCHAR(255) NULL DEFAULT NULL,
  `image2` VARCHAR(255) NULL DEFAULT NULL,
  `image3` VARCHAR(255) NULL DEFAULT NULL,
  `projectdescription` VARCHAR(1000) NOT NULL,
  `projectlink` VARCHAR(255) NOT NULL,
  `projectname` VARCHAR(255) NOT NULL,
  `video` VARCHAR(255) NULL DEFAULT NULL,
  `persona_id` BIGINT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `FKh9q3ib0v2a6x56ch8dbcw40by` (`persona_id` ASC) VISIBLE,
  CONSTRAINT `FKh9q3ib0v2a6x56ch8dbcw40by`
    FOREIGN KEY (`persona_id`)
    REFERENCES `bbddportfolio`.`persona` (`id`)
    ON DELETE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 2
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`rol`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`rol` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `rol_nombre` VARCHAR(255) NULL DEFAULT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 3
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`skill_tipo`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`skill_tipo` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `typename` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 6
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`skill`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`skill` (
  `id` BIGINT NOT NULL AUTO_INCREMENT,
  `levelnumber` INT NOT NULL,
  `skilldescription` VARCHAR(1000) NULL DEFAULT NULL,
  `skillname` VARCHAR(255) NOT NULL,
  `persona_id` BIGINT NOT NULL,
  `skill_tipo_id` BIGINT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `FKq5lt52vexik5gkhcy4v6r03eb` (`persona_id` ASC) VISIBLE,
  INDEX `FKlbbjqoektu1bs5u7mio0jxmst` (`skill_tipo_id` ASC) VISIBLE,
  CONSTRAINT `FKlbbjqoektu1bs5u7mio0jxmst`
    FOREIGN KEY (`skill_tipo_id`)
    REFERENCES `bbddportfolio`.`skill_tipo` (`id`),
  CONSTRAINT `FKq5lt52vexik5gkhcy4v6r03eb`
    FOREIGN KEY (`persona_id`)
    REFERENCES `bbddportfolio`.`persona` (`id`)
    ON DELETE CASCADE)
ENGINE = InnoDB
AUTO_INCREMENT = 4
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `bbddportfolio`.`usuario_rol`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `bbddportfolio`.`usuario_rol` (
  `usuario_id` INT NOT NULL,
  `rol_id` INT NOT NULL,
  PRIMARY KEY (`usuario_id`, `rol_id`),
  INDEX `FK610kvhkwcqk2pxeewur4l7bd1` (`rol_id` ASC) VISIBLE,
  CONSTRAINT `FK610kvhkwcqk2pxeewur4l7bd1`
    FOREIGN KEY (`rol_id`)
    REFERENCES `bbddportfolio`.`rol` (`id`),
  CONSTRAINT `FKbyfgloj439r9wr9smrms9u33r`
    FOREIGN KEY (`usuario_id`)
    REFERENCES `bbddportfolio`.`usuario` (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
