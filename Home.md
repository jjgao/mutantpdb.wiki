Welcome to the mutantpdb wiki!

## Gists

#### Get a list of PDB ids

```java
SparkSession ss = SaprkUtils.getSparkSession();

// Load mutation dataframe
Dataset<Row> mutations = ss.read().parquet("/home/strokach/working/mmtf-workshop/mutantpdb/target/classes/mutations");

// Get a list of pdb ids
List<String> pdb_ids = mutations.select("pdbId").distinct().map(new MapFunction<Row, String>() {
    public String call(Row row) {
        return row.getString(0);
    }
}, Encoders.STRING()).collectAsList();

// Load mmtf files for those pdb ids
JavaPairRDD<String, StructureDataInterface> chains = MmtfReader
        .downloadMmtfFiles(pdb_ids, sc)
        .flatMapToPair(new StructureToPolymerChains());
```