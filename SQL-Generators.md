## Datatypes

Known datatypes are mapped to valid datatypes in the corresponding SQL dialect (see Example below)

Type  | PostgreSQL | Oracle SQL | MySQL | MS SQL | Db2
-- | -- | -- | -- | -- | --
**Integer** | `BIGINT`, `INT`, `INT2`, `INT4`, `INT8`, `INTEGER`, `SMALLINT` | `INTEGER` | `BIGINT`, `INT`, `MEDIUMINT`, `SMALLINT`, `TINYINT` | `BIGINT`, `INT`, `SMALLINT`, `TINYINT`  | `BIGINT`, `INTEGER`, `SMALLINT` |
**Float Types** | `FLOAT`, `REAL` | `BINARY_DOUBLE`, `BINARY_FLOAT` | `DOUBLE`, `FLOAT`  |  `FLOAT`, `REAL` | `DOUBLE`, `FLOAT`, `REAL` |
**Decimal** | `DECIMAL`, `NUMERIC` | `NUMBER`, `DECIMAL`, `NUMERIC` | `NUMBER`, `DECIMAL` | `DECIMAL`, `NUMERIC`  |  `DECIMAL`, `NUMERIC` |
**Varchar** | `VARCHAR` | `VARCHAR2`, `VARCHAR`  | `VARCHAR`  | `VARCHAR`, `NVARCHAR` | `VARCHAR` |
**Char** | `CHAR`, `CHARACTER` | `CHAR`  | `CHAR`  | `CHAR`, `NCHAR`  | `CHAR` |
**Date** | `DATE` | `DATE`  | `DATE`  | `DATE`  | `DATE` |
**Date Time** | `TIMESTAMP`, `TIME` | `TIMESTAMP`  | `TIMESTAMP`, `TIME`  | `DATETIME2`, `DATETIME`, `SMALLDATETIME`, `DATETIMEOFFSET`, `TIME` | `TIMESTAMP`, `TIME` |
**Blob** | `BYTEA`, `IO` | `BLOB`  | `BLOB`  | `VARBINARY`, `IMAGE` | `BLOB` |
**Clob** | `TEXT` | `CLOB` |  `CLOB` | `TEXT`, `NTEXT`  | `CLOB` |
**Boolean** | `BOOLEAN` |   | `BOOLEAN`  | `BIT`  | |


> _v0.3.0_


## Example

*ER Model*
```
erdiagram Model

entity E1 {
    id: INTEGER key
    name: CHARACTER
}
```

*PostgreSQL*
```sql
CREATE TABLE E1 (
	id INTEGER,
	name CHARACTER,
	PRIMARY KEY (id)
);
```

*Oracle SQL*
```sql
CREATE TABLE E1 (
	id INTEGER,
	name CHAR,	-- type mapped from: CHARACTER
	PRIMARY KEY (id)
);
```

*MySQL*
```sql
CREATE TABLE E1 (
	id BIGINT,	-- type mapped from: INTEGER
	name CHAR,	-- type mapped from: CHARACTER
	PRIMARY KEY (id)
);
```

*MS SQL*
```sql
CREATE TABLE E1 (
	id BIGINT,	-- type mapped from: INTEGER
	name CHAR,	-- type mapped from: CHARACTER
	PRIMARY KEY (id)
);
```

*Db2*
```sql
CREATE TABLE E1 (
	id INTEGER NOT NULL,	-- added NULL constraint
	name CHAR,	-- type mapped from: CHARACTER
	PRIMARY KEY (id)
);
```





