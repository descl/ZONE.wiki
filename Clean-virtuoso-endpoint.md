
dump_nquads ('/apps/backupProcedure13dec/datas', 1, 1000000000, 1);
ld_dir ('/apps/backupProcedure13dec/datas/','*.nq.gz','http://localhost:8890/');
SQL> rdf_loader_run();
Done. -- 13116448 msec.
