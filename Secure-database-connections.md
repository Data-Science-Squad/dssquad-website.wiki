
# R

- Set environment variables using `Sys.setenv()`, e.g. `Sys.setenv(CASKEY5_USERNAME = "")`
- Retrieve environment variables using `Sys.getenv()`, e.g. `Sys.getenv("CASKEY5_USERNAME")`

```
library(RMySQL)
library(DBI)

conn <- dbConnect(
  MySQL(), 
  user = Sys.getenv("CASKEY5_USERNAME"), 
  password = Sys.getenv("CASKEY5_PASSWORD"),
  host = Sys.getenv("CASKEY5_HOST"),
  dbname = 'caskey5_buffaloCrime', 
  port = 3306
)

dbDisconnect(conn)
```

# Python

```

```