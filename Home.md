Welcome to the mutantpdb wiki!

## Gists

#### Get a list of PDB ids

```java
SparkSession ss = SaprkUtils.getSparkSession();

// Load mutation dataframe
Dataset<Row> mutations = ss.read().parquet("/home/strokach/working/mmtf-workshop/mutantpdb/target/classes/mutations");

// Get a list of pdb ids (e.g. '1PES')
List<String> pdb_ids = mutations.select("pdbId").distinct().map(new MapFunction<Row, String>() {
    public String call(Row row) {
        return row.getString(0);
    }
}, Encoders.STRING()).collectAsList();
System.out.println(pdb_ids);

// Get a list of pdb chain ids (e.g. '1PES.C')
List<String> pdb_chains_ids = mutations.select("pdbId", "chainId").distinct().map(new MapFunction<Row, String>() {
    public String call(Row row) {
        return row.getString(0) + "." + row.getString(1);
    }
}, Encoders.STRING()).collectAsList();
System.out.println(pdb_chains_ids);

// Load mmtf files for those pdb ids
JavaPairRDD<String, StructureDataInterface> chains = MmtfReader
        .downloadMmtfFiles(pdb_ids, sc)
        .flatMapToPair(new StructureToPolymerChains())
        .filter(t -> pdb_chains_ids.contains(t._1));

```