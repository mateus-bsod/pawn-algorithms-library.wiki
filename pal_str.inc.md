
#### PAL/pal_str.inc
```pawn
stock PAL::Str_IsEmpty(const text[])
stock PAL::Str_IsNumeric(const text[])
stock PAL::Str_IsAlpha(const text[])
stock PAL::Str_ToUpper(text[])
stock PAL::Str_ToLower(text[])
stock PAL::Str_Trim(text[])
stock PAL::Str_StartsWith(text[], prefix[])
stock PAL::Str_CountChar(text[], ch[])
stock PAL::Str_Replace(text[], find[], replace[])
stock PAL::Str_Explode(const text[], dest[][], max_parts, delim = '|')
stock PAL::Str_HasDigit(text[])
stock PAL::Str_HasSymbol(const text[])

[in @version 1100]
+ stock PAL::FixText(string[]) [Credits: https://portalsamp.com/showthread.php?tid=1147]
```
#### Example of Use (PAL/pal_str.inc):
```pawn
new bct[] = "    Mateus.Gosta.De.BlackMetal    ";

PAL::Str_Trim(bct);
printf(bct);                                                           // Print Result: Mateus.Gosta.De.BlackMetal

printf("%d", PAL::Str_CountChar(bct, "A"));                            // Print Result: 0
printf("%d", PAL::Str_CountChar(bct, "a"));                            // Print Result: 4
printf("%d", PAL::Str_HasDigit(bct));                                  // Print Result: 0
printf("%d", PAL::Str_HasDigit("3 jogos para 3 tigres infelizes"));    // Print Result: 2
printf("%d",PAL::Str_HasSymbol("Mateus123"));                          // Print Result: 0
printf("%d",PAL::Str_HasSymbol("Mateus@123"));                         // Print Result: 1
printf("%d",PAL::Str_HasSymbol("Black Metal"));                        // Print Result: 0
printf("%d",PAL::Str_HasSymbol("Black_Metal"));                        // Print Result: 1
printf("%d",PAL::Str_HasSymbol("123!"));                               // Print Result: 1

PAL::Str_ToLower(bct);
printf(bct);                                                           // Print Result: mateus.gosta.de.blackmetal

PAL::Str_ToUpper(bct);
printf(bct);                                                           // Print Result: MATEUS.GOSTA.DE.BLACKMETAL

PAL::Str_Replace(bct, "Gosta", "Odeia");
printf(bct);                                                           // Print Result: MATEUS.Odeia.DE.BLACKMETAL

PAL::Str_Replace(bct, ".", "-");
printf(bct);                                                           // Print Result: MATEUS-Odeia-DE-BLACKMETAL

new parts[4][32];
PAL::Str_Explode(bct, parts, 4, '-');
printf("%s", parts[0]);                                                // Print Result: MATEUS 

printf("%s", (PAL::Str_StartsWith(bct, "Mateus") ? "true" : "false")); // Print Result: true
printf("%s", (PAL::Str_IsAlpha(bct) ? "true" : "false"));              // Print Result: false (tem caracteries especiais)
printf("%s", (PAL::Str_IsNumeric(bct) ? "true" : "false"));            // Print Result: false
printf("%s", (PAL::Str_IsEmpty(bct) ? "true" : "false"));              // Print Result: false

```