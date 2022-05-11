---
Aliases: 
---

## The understanding of the problem:

- The function `get_next_line` needs to read a file and return a the line read for the each call of the function.
	- Examples:
		- call 1) read the first line;
		- call 2) read the second line;
		- so on, so forth;

***Tests***

- What if you have a buffer filled with more than one line?
	- you call `gnl` and it fill its buffer; then the buffer's content hold more than one line.
- What if you filled your buffer but it doesn't have enough space to hold a entire line?
	- you call `gnl` and it fill the buffer, but while you were scanning it you didn't find a full line.


***Modules diagram***

```mermaid
	graph TD

	%% NAMES %%
	call_GNL(["call GNL"]) 
	first_scanning{First scanning?}
	found_eol{Found end of line?}
	c1(( ))
	c2(( ))
	c3(( ))
	cf(( ))
	%% END %%

	call_GNL --> 
	first_scanning --> c1
						c1 -- y -->        fill_buffer
						c1 -- n --> c2 --> keep_scanning

		fill_buffer
		fill_buffer --> c2

	keep_scanning -->
	found_eol --> c3
						c3 -- y --> cf
						c3 -- n --> save_content_first
						
	save_content_first -->
	refill -->
	save_content_new -->
	join_contents -->
	
	found_eol_2 -- y --> cf
	found_eol_2 -- n --> refill
	
	cf --> return_line_readed
```

***Block diagram***

	ID:202205060919

%%[[]]%%

