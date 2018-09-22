# DB Schema

## Entity Relationship Diagram
![blogram-erd](images/blogram-erd.png)

## DDL
### member table
```sql
CREATE TABLE `member` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `email` varchar(45) NOT NULL,
  `name` varchar(45) NOT NULL,
  `birthDate` datetime DEFAULT NULL,
  `password` varchar(45) NOT NULL,
  `creadtedDate` datetime NOT NULL,
  `modifedDate` datetime NOT NULL,
  `lastLoginTime` datetime NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `email_UNIQUE` (`email`),
  UNIQUE KEY `id_UNIQUE` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### role table
```sql
CREATE TABLE `role` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `roleName` varchar(45) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `roleName_UNIQUE` (`roleName`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### member_role table
```sql
CREATE TABLE `member_role` (
  `memberId` int(11) NOT NULL,
  `roleId` int(11) NOT NULL,
  `createdDate` datetime NOT NULL,
  `modifiedDate` datetime NOT NULL,
  KEY `fk_MemberRole_Member1_idx` (`memberId`),
  KEY `fk_MemberRole_Role1_idx` (`roleId`),
  CONSTRAINT `fk_MemberRole_Member1` FOREIGN KEY (`memberId`) REFERENCES `member` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `fk_MemberRole_Role1` FOREIGN KEY (`roleId`) REFERENCES `role` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### category table
```sql
CREATE TABLE `category` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(45) NOT NULL,
  `memberId` int(11) NOT NULL,
  `parentId` int(11) NOT NULL,
  `createdDate` datetime NOT NULL,
  `modifiedDate` datetime NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_Category_Member1_idx` (`memberId`),
  KEY `fk_Category_Category1_idx` (`parentId`),
  CONSTRAINT `fk_Category_Category1` FOREIGN KEY (`parentId`) REFERENCES `category` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `fk_Category_Member1` FOREIGN KEY (`memberId`) REFERENCES `member` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### post table
```sql
CREATE TABLE `post` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `title` varchar(45) NOT NULL,
  `content` longtext NOT NULL,
  `deleted` tinyint(4) NOT NULL,
  `privacy` varchar(45) NOT NULL,
  `likeCount` int(11) NOT NULL,
  `viewCount` int(11) NOT NULL,
  `hateCount` int(11) NOT NULL,
  `memberId` int(11) NOT NULL,
  `categoryId` int(11) NOT NULL,
  `createdDate` varchar(45) NOT NULL,
  `modifiedDate` varchar(45) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_Post_Member1_idx` (`memberId`),
  KEY `fk_Post_Category1_idx` (`categoryId`),
  CONSTRAINT `fk_Post_Category1` FOREIGN KEY (`categoryId`) REFERENCES `category` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION,
  CONSTRAINT `fk_Post_Member1` FOREIGN KEY (`memberId`) REFERENCES `member` (`id`) ON DELETE NO ACTION ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```