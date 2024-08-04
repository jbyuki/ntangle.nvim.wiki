The objective is to achieve comprehensive support for [ntangle.nvim](https://github.com/jbyuki/ntangle.nvim) in Neovim, including features like LSP and syntax highlighting directly within the literate programming files.

![Screenshot 2024-08-04 204429](https://github.com/user-attachments/assets/de762efd-a517-4005-9a8c-9329985c537d)
> LSP and syntax highlighting directly in the literate programming file

To this end, [ntangle-inc.nvim](https://github.com/jbyuki/ntangle-inc.nvim.git) introduces **incremental tangling**. This approach involves the use of hidden buffers that are updated whenever changes are made to the literate buffer. Analysis, such as LSP operations, is performed on these hidden buffers, and the results are then reflected back in the main buffer.

```
      ┌───────────┐                                      ┌─────────┐
      │test.lua.t2│                                      │file1.lua│
      ├───────────┴─────────────────┐   ntangle-inc      ├─────────┴───────────────────┐          ┌────────────────────┐
      │ :: file1.lua                │ ────────────────►  │ print("hello from file 1")  │ ◄──────► │LSP Client 1        │
      │ print("hello from file 1")  │ ◄────────────────  │                             │          │(lua_ls)            │
      │                             │  LSP, highlight    └─────────────────────────────┘          └────────────────────┘
      │ :: file2.lua                │                    ┌─────────┐
      │ print("hello from file 2")  │                    │file2.lua│                                                      
      │                             │   ntangle-inc      ├─────────┴───────────────────┐          ┌────────────────────┐  
      │ :: file3.py                 │ ────────────────►  │ print("hello from file 2")  │ ◄──────► │LSP Client 2        │  
      │ print("hello from python")  │ ◄────────────────  │                             │          │(lua_ls)            │  
      │                             │  LSP, highlight    └─────────────────────────────┘          └────────────────────┘  
      │                             │                    ┌────────┐
      │                             │                    │file3.py│                                                       
      │                             │   ntangle-inc      ├────────┴────────────────────┐          ┌────────────────────┐  
      │                             │ ────────────────►  │ print("hello from python")  │ ◄──────► │LSP Client 3        │  
      │                             │ ◄────────────────  │                             │          │(pyright)           │  
      └─────────────────────────────┘  LSP, highlight    └─────────────────────────────┘          └────────────────────┘  


```