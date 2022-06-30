```sql
DELETE FROM `nv4_vi_faq_config` WHERE `config_name`='type_main';
INSERT INTO `nv4_vi_faq_config` (`config_name`, `config_value`) VALUES ('per_page', '30');
INSERT INTO `nv4_vi_faq_config` (`config_name`, `config_value`) VALUES ('per_cat', '5');
```