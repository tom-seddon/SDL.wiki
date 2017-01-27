1. Add to your project's copy of `imconfig.h`:

   ```
    #define ImDrawIdx unsigned int
    
    #define IMGUI_OVERRIDE_DRAWVERT_STRUCT_LAYOUT \
    struct ImDrawVert {\
        ImVec2 pos;\
        ImU32 col;\
        ImVec2 uv;\
    }
   ```

2. Use the `SDL_Texture` pointer as your `TexID`

3. Use something like this code to draw:

   ```
    void Window::RenderImGuiDrawData() {
        ImDrawData *draw_data=ImGui::GetDrawData();
        if(!draw_data) {
            return;
        }
    
        if(!draw_data->Valid) {
            return;
        }
    
        for(int i=0;i<draw_data->CmdListsCount;++i) {
            ImDrawList *draw_list=draw_data->CmdLists[i];
    
            int idx_buffer_pos=0;
    
            SDL_Vertex *vertices=(SDL_Vertex *)&draw_list->VtxBuffer[0];
            int num_vertices=(int)(draw_list->VtxBuffer.size());
    
            for(const ImDrawCmd &cmd:draw_list->CmdBuffer) {
                SDL_Rect clip_rect={
                    (int)cmd.ClipRect.x,
                    (int)cmd.ClipRect.y,
                    (int)(cmd.ClipRect.z-cmd.ClipRect.x),
                    (int)(cmd.ClipRect.w-cmd.ClipRect.y),
                };
    
                SDL_RenderSetClipRect(m_renderer,&clip_rect);
    
                if(cmd.UserCallback) {
                    (*cmd.UserCallback)(draw_list,&cmd);
                } else {
                    SDL_Texture *texture=(SDL_Texture *)cmd.TextureId;
    
                    int *indices=(int *)&draw_list->IdxBuffer[idx_buffer_pos];
                    assert(idx_buffer_pos+(int)cmd.ElemCount<=draw_list->IdxBuffer.size());
    
                    rc=SDL_RenderGeometry(m_renderer,texture,vertices,num_vertices,indices,cmd.ElemCount,NULL);
    
                    idx_buffer_pos+=cmd.ElemCount;
                }
            }
        }
        SDL_RenderSetClipRect(m_renderer,NULL);
    }
   ```
