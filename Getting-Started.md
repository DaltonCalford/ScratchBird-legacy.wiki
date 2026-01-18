# Getting Started

**Status:** Alpha documentation (in progress)
**Last Updated:** 2026-01-09

This guide gets you from install to first query using ScratchBird native or
emulated protocol listeners.

## 1) Install or Build

Choose a platform guide:
- [Docker](installation/Docker.md)
- [Linux](installation/Linux.md)
- [Windows](installation/Windows.md)
- [macOS](installation/macOS.md)

## 2) Start the Server

```bash
# Start server (default ports)
sb_server
```

Default ports:
- Native: 3092
- PostgreSQL: 5432
- MySQL: 3306
- Firebird: 3050

## 3) Connect

ScratchBird native (recommended):
```bash
sb_isql -H localhost -p 3092 -U admin -d mydb
```

PostgreSQL protocol:
```bash
psql -h localhost -p 5432 -U admin -d mydb
```

## 4) Run a Query

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO users (id, name) VALUES (1, 'Alice');
SELECT * FROM users;
```

## Next Steps

- [Language Guides](language-guides/README.md)
- [Command Line Tools](cli-tools/README.md)
- [Developers Guide](developer-guide/README.md)
