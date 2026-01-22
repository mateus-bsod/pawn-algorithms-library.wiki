### PAL/pal_search.inc
```pawn
stock PAL::Search_Jump(arr[], x, n)
stock PAL::Search_Binary(const arr[], size, value)
stock PAL::Search_First(const arr[], size, value)
stock PAL::Search_Last(const arr[], size, value)
stock PAL::Search_Linear(const arr[], size, value)
stock PAL::Search_interpolation(arr[], lo, hi, x)
```
#### Example of Use (PAL/pal_search.inc):
```pawn
new numbers[] = {
    5,12,3,7,3,9,20,33,42,18,27,14,6,2,11,8,19,25,31,44,
    52,41,36,29,23,17,10,4,1,13,15,16,21,22,24,26,28,30,32,34,
    35,37,38,39,40,43,45,46,47,48,49,50,51,53,54,55,56,57,58,59,
    60,61,62,63,64,65,66,67,68,69,70,71,72,73,74,75,76,77,78,79,
    80,81,82,83,84,85,86,87,88,89,90,91,92,93,94,95,96,97,98,99,
    100,105,110,115,120,125,130,135,140,145,150,155,160,165,170,175,180,185,190,195,
    200,210,220,230,240,250,260,270,280,290,300,310,320,330,340,350,360,370,380,390,
    400,420,440,460,480,500,520,540,560,580,600,620,640,660,680,700,720,740,760,780,
    800,820,840,860,880,900,920,940,960,980,1000
};

new numbers_sorted[] = {
    1,2,3,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,
    20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,
    40,41,42,43,44,45,46,47,48,49,50,51,52,53,54,55,56,57,58,59,
    60,61,62,63,64,65,66,67,68,69,70,71,72,73,74,75,76,77,78,79,
    80,81,82,83,84,85,86,87,88,89,90,91,92,93,94,95,96,97,98,99,
    100,105,110,115,120,125,130,135,140,145,150,155,160,165,170,175,180,185,190,195,
    200,210,220,230,240,250,260,270,280,290,300,310,320,330,340,350,360,370,380,390,
    400,420,440,460,480,500,520,540,560,580,600,620,640,660,680,700,720,740,760,780,
    800,820,840,860,880,900,920,940,960,980,1000
};

// ----------------------------
// BENCH CONFIG
// ----------------------------

new runs = 100000;
new start, total;
new Float:avg_ms;
new index;
new value = 980;

// ----------------------------
// LINEAR SEARCH
// ----------------------------

start = GetTickCount();
for (new i = 0; i < runs; i++)
{
    index = PAL::Search_Linear(numbers, sizeof numbers, value);
}
total = GetTickCount() - start;
avg_ms = float(total) / float(runs);

printf("\n[Linear Search]");
printf("Index: %d", index);
printf("Average time: %.5f ms", avg_ms);

// ----------------------------
// BINARY SEARCH
// ----------------------------

start = GetTickCount();
for (new i = 0; i < runs; i++)
{
    index = PAL::Search_Binary(numbers_sorted, sizeof numbers_sorted, value);
}
total = GetTickCount() - start;
avg_ms = float(total) / float(runs);

printf("\n[Binary Search]");
printf("Index: %d", index);
printf("Average time: %.5f ms", avg_ms);

// ----------------------------
// JUMP SEARCH
// ----------------------------

start = GetTickCount();
for (new i = 0; i < runs; i++)
{
    index = PAL::Search_Jump(numbers_sorted, value, sizeof numbers_sorted);
}
total = GetTickCount() - start;
avg_ms = float(total) / float(runs);

printf("\n[Jump Search]");
printf("Index: %d", index);
printf("Average time: %.5f ms", avg_ms);

// ----------------------------
// INTERPOLATION SEARCH
// ----------------------------

start = GetTickCount();
for (new i = 0; i < runs; i++)
{
    index = PAL::Search_interpolation(
        numbers_sorted,
        0,
        sizeof numbers_sorted - 1,
        value
    );
}
total = GetTickCount() - start;
avg_ms = float(total) / float(runs);

printf("\n[Interpolation Search]");
printf("Index: %d", index);
printf("Average time: %.5f ms", avg_ms);

// ----------------------------
// FIRST OCCURRENCE
// ----------------------------

start = GetTickCount();
for (new i = 0; i < runs; i++)
{
    index = PAL::Search_First(numbers_sorted, sizeof numbers_sorted, 3);
}
total = GetTickCount() - start;
avg_ms = float(total) / float(runs);

printf("\n[First Occurrence]");
printf("Index: %d", index);
printf("Average time: %.5f ms", avg_ms);

// ----------------------------
// LAST OCCURRENCE
// ----------------------------

start = GetTickCount();
for (new i = 0; i < runs; i++)
{
    index = PAL::Search_Last(numbers_sorted, sizeof numbers_sorted, 3);
}
total = GetTickCount() - start;
avg_ms = float(total) / float(runs);

printf("\n[Last Occurrence]");
printf("Index: %d", index);
printf("Average time: %.5f ms", avg_ms);

```
```pawn
[Linear Search]
Index: 169
Average time: 0.00687 ms

[Binary Search]
Index: 169
Average time: 0.00088 ms

[Jump Search]
Index: 169
Average time: 0.00915 ms

[Interpolation Search]
Index: 169
Average time: 0.04095 ms

[First Occurrence]
Index: 2
Average time: 0.00016 ms

[Last Occurrence]
Index: 3
Average time: 0.00686 ms
```