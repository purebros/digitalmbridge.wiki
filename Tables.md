The database of Ermes Pro counts with the tables:

* blending
* countries
* deliveryCodes
* dlr
* gateway_errors
* gateways
* inbound
* locals_statuses
* mo_inbound
* mo_numbers
* monitor_delivery
* monitor_sending
* outbound
* outbound_temp
* qualities
* routes
* routing_errors
* sent
* sent_bkp
* sent_old
* sims
* sims_used
* user_country
* user_gateway
* users
* users_cp

**## Tables Description**


blending
id         | int(10) unsigned      | NO   | PRI | NULL    | auto_increment |
| user_id    | mediumint(8) unsigned | NO   | MUL | NULL    |                |
| quality_id | smallint(6)           | NO   | MUL | NULL    |                |
| gateway_id | smallint(5) unsigned  | NO   | MUL | NULL    |                |
| weight     | smallint(5) unsigned  | NO   |     | 100     |                |

countries
| id      | smallint(5) unsigned | NO   | PRI | NULL    | auto_increment |
| country | varchar(100)         | NO   | UNI | NULL    |                |
| prefix  | varchar(10)          | NO   | UNI | NULL    |                |
| code    | varchar(2)           | NO   | UNI | NULL    |                |

deliveryCodes
| code        | tinyint(1)   | NO   | PRI | NULL    |       |
| description | varchar(200) | YES  |     | NULL    |       |

dlr
| id              | bigint(20) unsigned  | NO   | PRI | NULL                | auto_increment |
| sent_id         | bigint(20) unsigned  | NO   |     | NULL                |                |
| user_id         | smallint(5) unsigned | NO   |     | NULL                |                |
| gateway_uuid    | varchar(255)         | YES  | UNI | NULL                |                |
| awaiting_dlr    | tinyint(1) unsigned  | YES  |     | 0                   |                |
| sms_part        | smallint(1) unsigned | NO   |     | NULL                |                |
| insert_date     | timestamp            | NO   | MUL | current_timestamp() |                |
| delivery_date   | varchar(255)         | YES  |     | NULL                |                |
| delivery_status | varchar(255)         | YES  | MUL | NULL                |                |

gateway_errors
| id              | int(11)              | NO   | PRI | NULL                | auto_increment                |
| recipient       | blob                 | NO   |     | NULL                |                               |
| delivery_status | varchar(255)         | NO   |     | NULL                |                               |
| count           | smallint(5) unsigned | NO   |     | NULL                |                               |
| last_date       | timestamp            | NO   |     | current_timestamp() | on update current_timestamp() |

gateways
| id                  | smallint(5) unsigned | NO   | PRI | NULL                | auto_increment |
| name                | varchar(255)         | NO   |     | NULL                |                |
| url                 | varchar(255)         | NO   |     | NULL                |                |
| username            | varchar(255)         | NO   |     | NULL                |                |
| password            | varchar(255)         | NO   |     | NULL                |                |
| clusters            | smallint(5) unsigned | YES  |     | 1                   |                |
| rate                | smallint(5) unsigned | YES  |     | 1                   |                |
| registered_delivery | tinyint(1) unsigned  | NO   |     | 1                   |                |
| priority_flag       | tinyint(1) unsigned  | NO   |     | 0                   |                |
| description         | varchar(2048)        | YES  |     | NULL                |                |
| monitor_port        | smallint(5) unsigned | NO   |     | NULL                |                |
| running_pm2         | smallint(6)          | NO   |     | 0                   |                |
| last_enquire        | timestamp            | NO   |     | current_timestamp() |                |

inbound
| id              | bigint(20) unsigned  | NO   | PRI | NULL                | auto_increment |
| user_id         | smallint(5) unsigned | NO   |     | NULL                |                |
| sent_id         | bigint(20) unsigned  | NO   |     | NULL                |                |
| customer_uuid   | varchar(255)         | YES  |     | NULL                |                |
| local_uuid      | varchar(255)         | YES  |     | NULL                |                |
| sender          | blob                 | NO   |     | NULL                |                |
| text            | varchar(255)         | NO   |     | NULL                |                |
| message_date    | varchar(255)         | NO   |     | NULL                |                |
| insert_date     | timestamp            | NO   |     | current_timestamp() |                |
| notified        | tinyint(1)           | NO   |     | 0                   |                |
| notified_date   | timestamp            | YES  |     | NULL                |                |
| notified_status | varchar(255)         | YES  |     | NULL                |                |
| cluster         | tinyint(3) unsigned  | YES  |     | 0                   |                |
| channel         | tinyint(1) unsigned  | NO   |     | 1                   |                |

local_statuses
| id    | tinyint(3) unsigned | NO   | PRI | NULL    |       |
| value | varchar(255)        | NO   |     | NULL    |       |

mo_inbound
| id              | bigint(20) unsigned | NO   | PRI | NULL                | auto_increment |
| uuid            | varchar(255)        | YES  |     | NULL                |                |
| sender          | blob                | NO   |     | NULL                |                |
| to_number       | varchar(20)         | NO   |     | NULL                |                |
| text            | varchar(255)        | NO   |     | NULL                |                |
| message_date    | varchar(255)        | NO   |     | NULL                |                |
| insert_date     | timestamp           | NO   |     | current_timestamp() |                |
| notified        | tinyint(1)          | NO   |     | 0                   |                |
| notified_date   | timestamp           | YES  |     | NULL                |                |
| notified_status | varchar(255)        | YES  |     | NULL                |                |
| cluster         | tinyint(3) unsigned | YES  |     | 0                   |                |

mo_numbers
| id        | bigint(20)           | NO   | PRI | NULL    | auto_increment |
| to_number | varchar(20)          | NO   | UNI | NULL    |                |
| user_id   | smallint(5) unsigned | NO   |     | 0       |                |

monitor_delivery
| type       | varchar(20) | NO   |     | NULL    |       |
| to_deliver | bigint(20)  | NO   |     | NULL    |       |

monitor_sending
| id          | smallint(5) unsigned  | NO   | PRI | NULL    | auto_increment |
| gateway_id  | smallint(20) unsigned | NO   | UNI | NULL    |                |
| outbound_id | bigint(20) unsigned   | NO   |     | NULL    |                |

outbound
| id               | bigint(20) unsigned  | NO   | PRI | NULL                | auto_increment                |
| user_id          | mediumint(8)         | NO   |     | NULL                |                               |
| recipient        | blob                 | NO   |     | NULL                |                               |
| country_id       | smallint(5) unsigned | YES  |     | NULL                |                               |
| text             | text                 | YES  |     | NULL                |                               |
| sms_part         | smallint(1) unsigned | NO   |     | NULL                |                               |
| alias            | varchar(20)          | YES  |     | NULL                |                               |
| quality          | varchar(1)           | NO   |     | NULL                |                               |
| gateway_id       | smallint(5) unsigned | YES  | MUL | 0                   |                               |
| local_status     | tinyint(1) unsigned  | NO   | MUL | 0                   |                               |
| local_uuid       | varchar(255)         | YES  |     | NULL                |                               |
| customer_uuid    | varchar(255)         | YES  |     | NULL                |                               |
| gateway_uuid     | varchar(255)         | YES  | UNI | NULL                |                               |
| insert_date      | timestamp            | NO   |     | current_timestamp() |                               |
| sent_date        | timestamp            | YES  |     | NULL                |                               |
| last_updated     | datetime             | YES  |     | NULL                | on update current_timestamp() |
| price            | decimal(6,4)         | NO   |     | 0.0000              |                               |
| cost             | decimal(6,4)         | NO   |     | 0.0000              |                               |
| delivery_date    | varchar(255)         | YES  |     | NULL                |                               |
| delivery_status  | varchar(255)         | YES  | MUL | NULL                |                               |
| notified         | tinyint(1)           | NO   | MUL | 0                   |                               |
| notified_date    | timestamp            | YES  |     | NULL                |                               |
| notified_status  | varchar(100)         | YES  |     | NULL                |                               |
| cluster          | tinyint(3) unsigned  | NO   |     | 0                   |                               |
| channel          | tinyint(1) unsigned  | NO   |     | 1                   |                               |
| routing_error_id | tinyint(3) unsigned  | YES  |     | 0                   |                               |
| priority         | tinyint(3) unsigned  | NO   |     | NULL                |                               |
| ip               | varchar(15)          | YES  |     | NULL                |                               |

outbound_temp
| id               | bigint(20) unsigned  | NO   | PRI | NULL                | auto_increment |
| user_id          | mediumint(8)         | NO   |     | NULL                |                |
| recipient        | blob                 | NO   |     | NULL                |                |
| country_id       | smallint(5) unsigned | YES  |     | NULL                |                |
| text             | text                 | YES  |     | NULL                |                |
| sms_part         | smallint(1) unsigned | NO   |     | NULL                |                |
| alias            | varchar(20)          | YES  |     | NULL                |                |
| quality          | varchar(1)           | NO   |     | NULL                |                |
| gateway_id       | smallint(5) unsigned | YES  | MUL | 0                   |                |
| local_status     | tinyint(1) unsigned  | NO   | MUL | 0                   |                |
| local_uuid       | varchar(100)         | NO   |     | NULL                |                |
| customer_uuid    | varchar(100)         | YES  |     | NULL                |                |
| gateway_uuid     | varchar(100)         | YES  | UNI | NULL                |                |
| insert_date      | timestamp            | NO   |     | current_timestamp() |                |
| sent_date        | timestamp            | YES  |     | NULL                |                |
| price            | decimal(6,4)         | NO   |     | NULL                |                |
| cost             | decimal(6,4)         | NO   |     | NULL                |                |
| delivery_date    | varchar(100)         | YES  |     | NULL                |                |
| delivery_status  | varchar(100)         | YES  | MUL | NULL                |                |
| notified         | tinyint(1)           | NO   | MUL | 0                   |                |
| notified_date    | timestamp            | YES  |     | NULL                |                |
| notified_status  | varchar(100)         | YES  |     | NULL                |                |
| cluster          | tinyint(3) unsigned  | NO   |     | 0                   |                |
| routing_error_id | tinyint(3) unsigned  | NO   |     | NULL                |                |
| priority         | tinyint(3) unsigned  | NO   |     | NULL                |                |
| ip               | varchar(15)          | YES  |     | NULL                |                |

qualities
| id      | smallint(6) | NO   | PRI | NULL    | auto_increment |
| sigla   | varchar(1)  | NO   |     | NULL    |                |
| quality | varchar(30) | NO   |     | NULL    |                |

routes
| id         | int(11)              | NO   | PRI | NULL    | auto_increment |
| gateway_id | smallint(5) unsigned | NO   | MUL | NULL    |                |
| country_id | smallint(5) unsigned | NO   | MUL | NULL    |                |
| quality    | smallint(6)          | NO   | MUL | NULL    |                |
| cost       | decimal(6,4)         | NO   |     | NULL    |                |

routing_errors
| id     | tinyint(3) unsigned | NO   | PRI | NULL    | auto_increment |
| errore | varchar(255)        | NO   |     | NULL    |                |

sent
| id                  | bigint(20) unsigned  | NO   | PRI | NULL                | auto_increment |
| user_id             | mediumint(8)         | NO   | MUL | NULL                |                |
| recipient           | blob                 | NO   |     | NULL                |                |
| country_id          | smallint(5) unsigned | YES  |     | NULL                |                |
| text                | varchar(918)         | YES  |     | NULL                |                |
| sms_part            | smallint(1) unsigned | NO   |     | NULL                |                |
| alias               | varchar(20)          | YES  |     | NULL                |                |
| quality             | varchar(1)           | NO   | MUL | NULL                |                |
| gateway_id          | smallint(5) unsigned | YES  | MUL | 0                   |                |
| local_status        | tinyint(1) unsigned  | NO   | MUL | 0                   |                |
| local_uuid          | varchar(255)         | NO   |     | NULL                |                |
| customer_uuid       | varchar(255)         | YES  |     | NULL                |                |
| gateway_uuid        | varchar(255)         | YES  | UNI | NULL                |                |
| insert_date         | timestamp            | NO   | MUL | current_timestamp() |                |
| sent_date           | timestamp            | YES  | MUL | NULL                |                |
| price               | decimal(6,4)         | NO   |     | 0.0000              |                |
| cost                | decimal(6,4)         | NO   |     | 0.0000              |                |
| delivery_date       | varchar(255)         | YES  |     | NULL                |                |
| delivery_status     | varchar(255)         | YES  | MUL | NULL                |                |
| registered_delivery | smallint(6)          | YES  |     | NULL                |                |
| notified            | tinyint(1)           | NO   | MUL | 0                   |                |
| notified_date       | timestamp            | YES  |     | NULL                |                |
| notified_status     | varchar(255)         | YES  |     | NULL                |                |
| cluster             | tinyint(3) unsigned  | NO   |     | 0                   |                |
| channel             | tinyint(1) unsigned  | NO   |     | 1                   |                |
| routing_error_id    | tinyint(3) unsigned  | YES  |     | 0                   |                |
| priority            | tinyint(3) unsigned  | YES  |     | NULL                |                |
| ip                  | varchar(15)          | YES  |     | NULL                |                |

sims
| id     | smallint(5) unsigned | NO   | PRI | NULL    | auto_increment |
| number | varchar(20)          | NO   |     | NULL    |                |
| active | tinyint(1)           | NO   |     | 1       |                |

sims_used
| id          | bigint(6) unsigned | NO   | PRI | NULL                | auto_increment                |
| sim_number  | varchar(20)        | NO   |     | NULL                |                               |
| recipient   | blob               | YES  |     | NULL                |                               |
| insert_date | timestamp          | NO   |     | current_timestamp() | on update current_timestamp() |

user_country
| id         | int(11)               | NO   | PRI | NULL    | auto_increment |
| user_id    | mediumint(8) unsigned | NO   | MUL | NULL    |                |
| country_id | smallint(5) unsigned  | NO   | MUL | NULL    |                |

user_gateway
| id         | bigint(20) unsigned   | NO   | PRI | NULL    | auto_increment |
| user_id    | mediumint(8) unsigned | NO   |     | NULL    |                |
| gateway_id | smallint(5) unsigned  | NO   |     | NULL    |                |
| quality    | smallint(6)           | NO   |     | NULL    |                |

users
| id                  | mediumint(8) unsigned | NO   | PRI | NULL    | auto_increment |
| created_by          | varchar(100)          | YES  |     | NULL    |                |
| username            | varchar(100)          | NO   | UNI | NULL    |                |
| password            | char(40)              | NO   |     | NULL    |                |
| alias               | varchar(16)           | YES  |     | NULL    |                |
| can_send            | tinyint(1)            | YES  |     | 0       |                |
| default_gateway     | smallint(6)           | YES  |     | NULL    |                |
| rate                | smallint(5) unsigned  | NO   |     | 10      |                |
| rate_duration       | tinyint(3) unsigned   | NO   |     | 1       |                |
| can_manage_users    | tinyint(1)            | YES  |     | 0       |                |
| max_children        | smallint(5) unsigned  | NO   |     | 10      |                |
| delivery_report_url | varchar(500)          | YES  |     | NULL    |                |
| dlr_rate            | smallint(5)           | NO   |     | 10      |                |
| dlr_rate_duration   | tinyint(3)            | NO   |     | 1       |                |
| mo_url              | varchar(500)          | YES  |     | NULL    |                |
| mo_rate             | smallint(5)           | NO   |     | 10      |                |
| mo_rate_duration    | tinyint(3)            | NO   |     | 1       |                |
| priority            | tinyint(3) unsigned   | NO   |     | 10      |                |
| netblock            | varchar(20)           | YES  |     | NULL    |                |
| last_success        | date                  | YES  |     | NULL    |                |
| daily_credits       | int(10) unsigned      | YES  |     | 1000000 |                |
| actual_credits      | int(10) unsigned      | YES  |     | 1000000 |                |

users_cp
| user_id      | int(11)      | NO   | PRI | NULL                |       |
| user_name    | varchar(150) | NO   |     | NULL                |       |
| user_email   | varchar(40)  | NO   |     | NULL                |       |
| user_pass    | varchar(255) | YES  |     | NULL                |       |
| pr_id        | varchar(240) | YES  |     | NULL                |       |
| joining_date | timestamp    | NO   |     | current_timestamp() |       |
| is_admin     | tinyint(4)   | NO   |     | 0                   |       |

