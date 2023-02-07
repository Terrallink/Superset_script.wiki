**ОСВ кредитор**

SELECT hkont as "Account",
kunnr as "Customer",
--waers as "Currency",
SUM(case when (SHKZG = 'S' and budat < '2021-01-01') then dmbtr when (SHKZG = 'H' and budat < '2021-01-01') then -dmbtr else 0 end) AS "Balance Carryforward",
SUM(case when (SHKZG = 'S' AND XNEGP is NULL and budat >= '2021-01-01' AND budat <= '2021-12-31') then dmbtr when (SHKZG = 'H' AND XNEGP = 'X' and budat >= '2021-01-01' AND budat <= '2021-12-31') then -dmbtr else 0 end) AS "Debit rept.period",
SUM(case when (SHKZG = 'H' AND XNEGP is NULL and budat >= '2021-01-01' AND budat <= '2021-12-31') then dmbtr when (SHKZG = 'S' AND XNEGP = 'X' and budat >= '2021-01-01' AND budat <= '2021-12-31') then -dmbtr else 0 end) AS "Credit rept.period",

SUM(case when (SHKZG = 'S' and budat < '2021-01-01') then dmbtr when (SHKZG = 'H' and budat < '2021-01-01') then -dmbtr else 0 end) +
SUM(case when (SHKZG = 'S' AND XNEGP is NULL and budat >= '2021-01-01' AND budat <= '2021-12-31') then dmbtr when (SHKZG = 'H' AND XNEGP = 'X' and budat >= '2021-01-01' AND budat <= '2021-12-31') then -dmbtr else 0 end) -
SUM(case when (SHKZG = 'H' AND XNEGP is NULL and budat >= '2021-01-01' AND budat <= '2021-12-31') then dmbtr when (SHKZG = 'S' AND XNEGP = 'X' and budat >= '2021-01-01' AND budat <= '2021-12-31') then -dmbtr else 0 end) AS "Accumulated balance"


FROM dbo.bsad
WHERE bukrs = 'RU05' AND 
--kunnr in ('0011857169', '0011857367') AND 
budat >= '2017-07-31' AND budat <= '2021-12-31'
GROUP BY kunnr, hkont--, waers

UNION ALL
SELECT hkont as "Account",
kunnr as "Customer",
--waers as "Currency",
SUM(case when (SHKZG = 'S' and budat < '2021-01-01') then dmbtr when (SHKZG = 'H' and budat < '2021-01-01') then -dmbtr else 0 end) AS "Balance Carryforward",
SUM(case when (SHKZG = 'S' AND XNEGP is NULL and budat >= '2021-01-01' AND budat <= '2021-12-31') then dmbtr when (SHKZG = 'H' AND XNEGP = 'X' and budat >= '2021-01-01' AND budat <= '2021-12-31') then -dmbtr else 0 end) AS "Debit rept.period",
SUM(case when (SHKZG = 'H' AND XNEGP is NULL and budat >= '2021-01-01' AND budat <= '2021-12-31') then dmbtr when (SHKZG = 'S' AND XNEGP = 'X' and budat >= '2021-01-01' AND budat <= '2021-12-31') then -dmbtr else 0 end) AS "Credit rept.period",

SUM(case when (SHKZG = 'S' and budat < '2021-01-01') then dmbtr when (SHKZG = 'H' and budat < '2021-01-01') then -dmbtr else 0 end) +
SUM(case when (SHKZG = 'S' AND XNEGP is NULL and budat >= '2021-01-01' AND budat <= '2021-12-31') then dmbtr when (SHKZG = 'H' AND XNEGP = 'X' and budat >= '2021-01-01' AND budat <= '2021-12-31') then -dmbtr else 0 end) -
SUM(case when (SHKZG = 'H' AND XNEGP is NULL and budat >= '2021-01-01' AND budat <= '2021-12-31') then dmbtr when (SHKZG = 'S' AND XNEGP = 'X' and budat >= '2021-01-01' AND budat <= '2021-12-31') then -dmbtr else 0 end) AS "Accumulated balance"


FROM dbo.bsid
WHERE bukrs = 'RU05' AND --kunnr in ('0011857169', '0011857367') AND 
budat >= '2017-07-31' AND budat <= '2021-12-31'
GROUP BY kunnr, hkont--, waers