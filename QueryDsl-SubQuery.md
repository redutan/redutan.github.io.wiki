# Pre-Information

* version : `querydsl:4.1.4`

## Domain-model

![Domain-model](https://camo.githubusercontent.com/531f222fb255dad813ba506120f7b251a913ec63/687474703a2f2f7777772e706c616e74756d6c2e636f6d2f706c616e74756d6c2f7376672f497976394232764d3234576941696242424c416576676862495751424545566435594a634c47393535314871326f33494c62316238413734623638686479705934586c3735336b753969534b5946666159364f6867323530555057354468677732616651495a335a6b4d334d30434e6a6d31414541473030)

# Count subquery in projection

## QueryDsl

```java
import static com.querydsl.core.types.dsl.DateTimeExpression.currentTimestamp;
import static com.querydsl.core.types.dsl.Expressions.asNumber;
import static com.querydsl.jpa.JPAExpressions.select;
import static com.querydsl.jpa.JPAExpressions.selectFrom;
...
QPartner partner = QPartner.partner;
QCompany company = QCompany.company;
QAd ad = QAd.ad;

from(partner)
    .where(predicate)
    .select(new QAccessPartner(
        partner,
        asNumber(
            select(company.count())
                .from(company)
                .where(company.block.eq(false))
                .where(company.partner.eq(partner))),
        asNumber(
            select(ad.count())
                .from(ad)
                .where(ad.company.in(
                    selectFrom(company)
                       .where(company.block.eq(false))
                       .where(company.partner.eq(partner))))
                .where(ad.adStatus.eq(AdStatus.APPROVAL))
                .where(ad.adStartDate.before(currentTimestamp()))
                .where(ad.adEndDate.after(currentTimestamp())))));
```

## Sql

```sql
SELECT p.*,
       (SELECT COUNT(*) FROM company WHERE block_yn = 'N' AND partner_no = p.partner_no) AS company_count,
       (SELECT COUNT(*) FROM ad
         WHERE company_no IN
             (SELECT company_no FROM company WHERE block_yn = 'N' AND partner_no = p.partner_no)
           AND ad_status = 'APPROVAL'
           AND ad_start_date < CURRENT_TIMESTAMP AND ad_end_date > CURRENT_TIMESTAMP
       ) AS AD_COUNT
  FROM partner p
 WHERE // predicate to sql
```

# CASE-WHEN subquery in projection

// TODO

# Subquery in WHERE Clause: in

## QueryDsl

```java
import static com.querydsl.core.types.dsl.DateTimeExpression.currentTimestamp;
import static com.querydsl.jpa.JPAExpressions.selectFrom;
...
BooleanBuilder predicates = new BooleanBuilder();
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
    SELECT ad_no FROM ad iad
     WHERE iad.ad_status = 'APPROVAL'
       AND iad.ad_start_date > CURRENT_TIMESTAMP
       AND iad.ad_end_date < CURRENT_TIMESTAMP
)
```

# Subquery in WHERE Clause: = (with max)

## QueryDsl

```java
import static com.amp.magazine.shared.repository.querydsl.ZonedDateTimeExpressions.currentTimestamp;
import static com.querydsl.jpa.JPAExpressions.select;
...
QCuratorRecommend cr = QCuratorRecommend.curatorRecommend;
BooleanBuilder predicates = new BooleanBuilder();
predicates.and(cr.recommendId.eq(
    select(cr.recommendId.max())
        .from(cr)
        .where(cr.openTs.loe(currentTimestamp())    // this <= right
                        .and(cr.open.eq(true))
                        .and(cr.saveTypeCode.eq(SaveTypeCode.REAL))
              )));
```

## Sql

```sql
WHERE recommend_id = (
    SELECT MAX(recommend_id) FROM recommend ir
     WHERE ir.open_ts <= CURRENT_TIMESTAMP
       AND ir.open_yn = 'Y'
       AND ir.save_type_code = 'REAL'
)
```