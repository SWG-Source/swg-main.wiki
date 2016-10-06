=Can't create more characters?=

Check the default_char_limits table and adjust accordingly:

	SQL> update default_char_limits set cluster_limit = 20000;
	SQL>commit;