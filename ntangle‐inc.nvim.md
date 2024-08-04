The objective is to achieve comprehensive support for [ntangle.nvim](https://github.com/jbyuki/ntangle.nvim) in Neovim, including features like LSP and syntax highlighting directly within the literate programming files.

![Screenshot 2024-08-04 204429](https://github.com/user-attachments/assets/de762efd-a517-4005-9a8c-9329985c537d)
> LSP and syntax highlighting directly in the literate programming file

To this end, [ntangle-inc.nvim](https://github.com/jbyuki/ntangle-inc.nvim.git) introduces **incremental tangling**. This approach involves the use of hidden buffers that are updated whenever changes are made to the literate buffer. Analysis, such as LSP operations, is performed on these hidden buffers, and the results are then reflected back in the main buffer.

<img src="https://github.com/user-attachments/assets/976e9bfe-89e1-4894-94d9-205d8875eb7a" width="800"/>
