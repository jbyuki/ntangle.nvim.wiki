The goal is to have full support for [ntangle.nvim](https://github.com/jbyuki/ntangle.nvim) into Neovim.

![Screenshot 2024-08-04 204429](https://github.com/user-attachments/assets/de762efd-a517-4005-9a8c-9329985c537d)
> LSP and syntax highlighting directly in the literate programming file

To archieve this [ntangle-inc.nvim](https://github.com/jbyuki/ntangle-inc.nvim.git) provides **incremental tangling**. The main idea is to use hidden buffers that are tangled each time the literate buffer is modified. All the analysis (ex. LSP) is done on those hidden buffers and the result is displayed back in the `.t2` file buffer. 

```
      ┌───────────┐                                      ┌─────────┐
      │test.lua.t2│                                      │file1.lua│
      ├───────────┴─────────────────┐    tangle-inc      ├─────────┴───────────────────┐          ┌────────────────────┐
      │ :: file1.lua                │ ────────────────►  │ print("hello from file 1")  │ ◄──────► │LSP Client 1        │
      │ print("hello from file 1")  │ ◄────────────────  │                             │          │(lua_ls)            │
      │                             │  LSP, highlight    └─────────────────────────────┘          └────────────────────┘
      │ :: file2.lua                │                    ┌─────────┐
      │ print("hello from file 2")  │                    │file2.lua│                                                      
      │                             │    tangle-inc      ├─────────┴───────────────────┐          ┌────────────────────┐  
      │ :: file3.py                 │ ────────────────►  │ print("hello from file 2")  │ ◄──────► │LSP Client 2        │  
      │ print("hello from python")  │ ◄────────────────  │                             │          │(lua_ls)            │  
      │                             │  LSP, highlight    └─────────────────────────────┘          └────────────────────┘  
      │                             │                    ┌────────┐
      │                             │                    │file3.py│                                                       
      │                             │    tangle-inc      ├────────┴────────────────────┐          ┌────────────────────┐  
      │                             │ ────────────────►  │ print("hello from python")  │ ◄──────► │LSP Client 3        │  
      │                             │ ◄────────────────  │                             │          │(pyright)           │  
      └─────────────────────────────┘  LSP, highlight    └─────────────────────────────┘          └────────────────────┘  

```