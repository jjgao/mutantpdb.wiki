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
// Need to create a mutable list so that we can remove missing pdbs
HashSet<String> pdb_ids_set = new HashSet<String>(pdb_ids);
pdb_ids_set.remove("4ZWH");
pdb_ids_set.remove("4ZWK");
pdb_ids_set.remove("5BPR");
pdb_ids_set.remove("5BNU");
System.out.println(pdb_ids_set);

// Get a list of pdb chain ids (e.g. '1PES.C')
List<String> pdb_chains_ids_list = mutations.select("pdbId", "chainId").distinct().map(new MapFunction<Row, String>() {
    public String call(Row row) {
        return row.getString(0) + "." + row.getString(1);
    }
}, Encoders.STRING()).collectAsList();
HashSet<String> pdb_chains_ids_set = new HashSet<String>(pdb_chains_ids_list);
System.out.println(pdb_chains_ids_set);

// Load mmtf files for those pdb ids
JavaPairRDD<String, StructureDataInterface> chains = MmtfReader
        .readSequenceFile(path, sc)
//                .downloadMmtfFiles(pdb_ids, sc)
        .filter(t -> pdb_ids_set.contains(t._1))
        .flatMapToPair(new StructureToPolymerChains())
        .filter(t -> pdb_chains_ids_set.contains(t._1));

System.out.println(chains.count());
```