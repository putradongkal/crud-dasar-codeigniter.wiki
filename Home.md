# Buat tabel database
`CREATE TABLE IF NOT EXISTS 'mahasiswa' (`
  `'nim' varchar(12) NOT NULL,`
  `'nama_mahasiswa' varchar(50) NOT NULL,`
  `'kelas' varchar(10) NOT NULL,`
  `'fakultas' varchar(20) NOT NULL`
`) ENGINE=InnoDB DEFAULT CHARSET=latin1;`

`ALTER TABLE 'mahasiswa'`
 `ADD PRIMARY KEY ('nim');`

