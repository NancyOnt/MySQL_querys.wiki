Welcome to the MySQL_querys wiki!

6_nov_2015

**INNER JOIN**

mysql -u ont -p -A last -e "SELECT ope_id, ope_gene, ope_ord, geg_name, cat_desc FROM operons INNER JOIN app_gen_cogs ON operons.ope_gene = app_gen_cogs.geg_gene INNER JOIN cats ON geg_name = cat_key WHERE ope_id IN ('id1','id2');" > COGS_Regulados