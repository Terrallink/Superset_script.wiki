SELECT ZUONR as "Assignment",
          BELNR as "Document Number",
          BLART as "Document type",
          DATE(substring(bldat
                         for 10)) as "Document Date",
          BSCHL as "Posting Key",
          DATE(substring(budat
                         for 10)) as "Posting Date",
          dmbtr as "Amount in local currency",
          wrbtr as "Amount in doc. currency",
          pswsl as "Document Currency",
          MWSKZ as "Tax Code",
          SGTXT as "Text",
          HKONT as "G/L Account",
          XREF3 as "Reference key 3",
          KOSTL as "Cost Center",
          PRCTR as "Profit Center",
          VBUND as "Trading Partner",
          KUNNR as "Account",
          AUGBL as "Clearing Document",
          DATE(substring(augdt
                         for 10)) as "Clearing Date",
          PROJK as "WBS element",
          XBLNR as "Reference"
   from dbo.bsad
   union all SELECT ZUONR as "Assignment",
                    BELNR as "Document Number",
                    BLART as "Document type",
                    DATE(substring(bldat
                                   for 10)) as "Document Date",
                    BSCHL as "Posting Key",
                    DATE(substring(budat
                                   for 10)) as "Posting Date",
                    dmbtr as "Amount in local currency",
                    wrbtr as "Amount in doc. currency",
                    pswsl as "Document Currency",
                    MWSKZ as "Tax Code",
                    SGTXT as "Text",
                    HKONT as "G/L Account",
                    XREF3 as "Reference key 3",
                    KOSTL as "Cost Center",
                    PRCTR as "Profit Center",
                    VBUND as "Trading Partner",
                    KUNNR as "Account",
                    AUGBL as "Clearing Document",
                    DATE(substring(augdt
                                   for 10)) as "Clearing Date",
                    PROJK as "WBS element",
                    XBLNR as "Reference"
   from dbo.bsid