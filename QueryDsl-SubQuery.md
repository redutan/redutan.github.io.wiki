# Pre-Information

* version : `querydsl:4.1.4`

# Count subquery in projection

## QueryDsl

```java

```

## Sql

```sql
```

# Subquery in WHERE Clause: in

## QueryDsl

```java
predicates.and(
    company.ads.contains(
        selectFrom(ad)
            .where(ad.adStatus.eq(AdStatus.APPROVAL)
                .and(ad.adStartDate.before(currentTimestamp()))
                .and(ad.adEndDate.after(currentTimestamp())))));
```

## Sql

```sql
...
WHERE ad IN (
    SELECT ad_no FROM ad
     WHERE ad_status = 'APPROVAL'
       AND ad_start_date > CURRENT_TIMESTAMP
       AND ad_end_date < CURRENT_TIMESTAMP
)
```

# Subquery in WHERE Clause: = (with max)

## QueryDsl

```java
```

## Sql

```sql
```