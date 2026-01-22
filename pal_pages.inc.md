
### PAL/pal_pages.inc
```pawn
stock PAL::GetPageBoundsIter(page, Iterator:itens, bool:itens_tem[], start_page, end_page, total_items, itens_per_page_)
stock PAL::GetPageBounds(page, start_page, end_page, total_items, itens_per_page_)
stock PAL::GetTotalPages(total_items, itens_per_page_)

[in @version 1100]
+ stock PAL::GetCurrentPage(current_item, itens_per_page_)
+ stock PAL::GetEndPage(total_items, itens_per_page_)
+ stock PAL::GetEndPageIter(Iterator:total_items, itens_per_page_)
* stock PAL::GetTotalPages(total_items, itens_per_page_) [Possible errors corrected.]
+ stock bool:PAL_HasSafeNextPage(current_page, total_items, itens_per_page_)
```
#### Example of Use (PAL/pal_pages.inc):
```pawn
new total_items = 30, page = 0, start, end;

PAL::GetPageBounds( page, start, end, total_items, 10);
printf("Page %d | Items %d to %d", page + 1, start, end);
page++;

PAL::GetPageBounds(page, start, end, total_items, 10);
printf("Page %d | Items %d to %d", page + 1, start, end);
page++;

PAL::GetPageBounds(page, start, end, total_items,10);
printf("Page %d | Items %d to %d", page + 1, start, end);

new total_pages = PAL::GetTotalPages( total_items, 10);
printf("Total pages: %d", total_pages);
```
```pawn
Page 1 | Items 0 to 10
Page 2 | Items 10 to 20
Page 3 | Items 20 to 30
Total pages: 3
```

