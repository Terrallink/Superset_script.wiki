SELECT ZUONR as "Assignment",
          BELNR as "Document Number",
          BLART as "Document type",
          DATE(substring(bldat
                         for 10)) as "Document Date",
          BSCHL as "Posting Key",
          DATE(substring(budat
                         for 10)) as "Posting Date", -dmbtr as "Amount in local currency", -wrbtr as "Amount in doc. currency",
                                                                                            waers as "Document Currency",
                                                                                            MWSK1 as "Tax Code",
                                                                                            SGTXT as "Text",
                                                                                            HKONT as "G/L Account",
                                                                                            EBELN as "Purchasing Doc.",
                                                                                            LIFNR as "Vendor",
                                                                                            PROJK as "WBS element",
                                                                                            XBLNR as "Reference"
   from dbo.bsak
   union all SELECT ZUONR as "Assignment",
                    BELNR as "Document Number",
                    BLART as "Document type",
                    DATE(substring(bldat
                                   for 10)) as "Document Date",
                    BSCHL as "Posting Key",
                    DATE(substring(budat
                                   for 10)) as "Posting Date", -dmbtr as "Amount in local currency", -wrbtr as "Amount in doc. currency",
                                                                                                      waers as "Document Currency",
                                                                                                      MWSK1 as "Tax Code",
                                                                                                      SGTXT as "Text",
                                                                                                      HKONT as "G/L Account",
                                                                                                      EBELN as "Purchasing Doc.",
                                                                                                      LIFNR as "Vendor",
                                                                                                      PROJK as "WBS element",
                                                                                                      XBLNR as "Reference"
   from dbo.bsik