---
title: "Delete Table"
author: "Joshua Hernandez"
date: 2026-06-16T00:00:00-01:00
description: "How to delete table in an SQL database."
type: technical_note
draft: false
---

## Create Table

{{< highlight sql >}}
-- Create table called adventurers
CREATE TABLE adventurers (
    -- string variable
    name varchar(255),
    -- integer variable
    age int,
    -- string variable
    race varchar(255),
    -- string variable
    weapon varchar(255)
)
{{< /highlight >}}

## Delete Table

{{< highlight sql >}}
-- Delete table
DROP TABLE adventurers
{{< /highlight >}}