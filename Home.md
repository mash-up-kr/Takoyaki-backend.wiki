### TB_USERS
```sql
CREATE TABLE `TB_USERS` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `email` varchar(50) NOT NULL,
  `nickname` varchar(50) NOT NULL,
  `password` varchar(12) NOT NULL,
  `salt` varchar(45) NOT NULL,
  `create_at` varchar(45) NOT NULL,
  `profile_url` varchar(128) DEFAULT NULL,
  `introduce` varchar(256) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `email_UNIQUE` (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### TB_REPORTS
```sql
CREATE TABLE `TB_REPORTS` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `comment_id` int(11) DEFAULT NULL,
  `user_id` int(11) NOT NULL,
  `region_id` int(11) DEFAULT NULL,
  `truck_name` varchar(45) NOT NULL,
  `latitude` double NOT NULL,
  `longitude` double NOT NULL,
  `description` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### TB_REVIEWS
```sql
CREATE TABLE `TB_REVIEWS` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `report_id` int(11) NOT NULL,
  `review` varchar(255) NOT NULL,
  `star` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### TB_FAVORITES
```sql
CREATE TABLE `TB_FAVORITES` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `report_id` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### TB_MISSIONS
```sql
CREATE TABLE `TB_MISSIONS` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL,
  `mission_name` varchar(45) NOT NULL,
  `clear_count` int(11) NOT NULL,
  `step_one` tinyint(4) NOT NULL,
  `step_two` tinyint(4) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### TB_REGIONS
```sql
CREATE TABLE `TB_REGIONS` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `region_name` varchar(10) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `region_name_UNIQUE` (`region_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### TB_TRUCK_IMAGES
```sql
CREATE TABLE `TB_TRUCK_IMAGES` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `report_id` int(11) NOT NULL,
  `truck_image_url` varchar(255) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```