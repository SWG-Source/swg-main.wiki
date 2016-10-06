=Can't create more characters?=

Check the default_char_limits table and adjust accordingly:

select * from default_char_limits;

	ACCOUNT_LIMIT CLUSTER_LIMIT 
	-------------                ------------- 
	20                                  1000 
	SQL> update default_char_limits set cluster_limit = 20000;
	SQL>commit;