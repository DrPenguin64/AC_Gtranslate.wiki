Files on drive:

files/
foresta.map - Linker map of .o files compiled.
foresta.rel - Contains some code of the game. See
https://wiki.tockdom.com/wiki/REL_(File_Format)

main.dol - Contains a lot of code of the game.
From CUSTOM MARIO KART WIKI:[text](url)
main.dol
main.dol is the name given to the main executable of [Wii](https://wiki.tockdom.com/wiki/Wii) and [GameCube](https://wiki.tockdom.com/wiki/GameCube) games. It is not a named file on the game disk, but rather the name given to the section of the disk containing the main executable. It uses the [DOL format](https://wiki.tockdom.com/wiki/DOL_(File_Format)). [Mario Kart Wii](https://wiki.tockdom.com/wiki/Mario_Kart_Wii)'s main.dol contains quite a lot of generic library code, but most of the game specific logic is in [StaticR.rel](https://wiki.tockdom.com/wiki/StaticR.rel).

static.map tells you the memory locations of symbols in main.dol. (STATIC MEMORY)
foresta.map tells you the memory locations of symbols in foresta.rel. (dynamic memory)

foresta.map-> m_bg_tex = main textures for outside




  000810a0 000008 000810a0  4 furniture_tex_data$758 	m_submenu_ovl.o 
  000810a8 000008 000810a8  4 haniwa_tex_data$759 	m_submenu_ovl.o 
  000810b0 000008 000810b0  4 fossil_tex_data$760 	m_submenu_ovl.o 
  000810b8 000008 000810b8  4 unknown_tex_data$761 	m_submenu_ovl.o 
  000810c0 000060 000810c0  4 present_tex_data$762 	m_submenu_ovl.o 
  00081120 000020 00081120  4 binsen_tex_table$763 	m_submenu_ovl.o 
  00081140 000020 00081140  4 money_tex_table$764 	m_submenu_ovl.o 
  00081160 0002e0 00081160  4 tool_tex_table$765 	m_submenu_ovl.o 
  00081440 000140 00081440  4 fish_tex_table$766 	m_submenu_ovl.o 
  00081580 000008 00081580  4 cloth_tex_table$767 	m_submenu_ovl.o 
  00081588 000188 00081588  4 etc_tex_table$768 	m_submenu_ovl.o 
  00081710 000008 00081710  4 carpet_tex_table$769 	m_submenu_ovl.o 
  00081718 000008 00081718  4 wall_tex_table$770 	m_submenu_ovl.o 
  00081720 000040 00081720  4 food_tex_table$771 	m_submenu_ovl.o 
  00081760 000058 00081760  4 plant_tex_table$772 	m_submenu_ovl.o 
  000817b8 000008 000817b8  4 minidisk_tex_table$773 	m_submenu_ovl.o 
  000817c0 000080 000817c0  4 etc2_tex_table$774 	m_submenu_ovl.o 
  00081840 000300 00081840  4 ticket_tex_table$775 	m_submenu_ovl.o 
  00081b40 000168 00081b40  4 insect_tex_table$776 	m_submenu_ovl.o 
  00081ca8 000030 00081ca8  4 hukuro_tex_table$777 	m_submenu_ovl.o 
  00081cd8 000020 00081cd8  4 kabu_tex_table$778 	m_submenu_ovl.o 
  00081cf8 000040 00081cf8  4 item_tex_data_table$779 	m_submenu_ovl.o 