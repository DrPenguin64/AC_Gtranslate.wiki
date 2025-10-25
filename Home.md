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
 wls_1_v = player model



`  000810a0 000008 000810a0  4 furniture_tex_data58 	m_submenu_ovl.o `
  `000810a8 000008 000810a8  4 haniwa_tex_data59 	m_submenu_ovl.o `
  `000810b0 000008 000810b0  4 fossil_tex_data60 	m_submenu_ovl.o `
00131ec0 000080 00131ec0 32 boy_1_horn_tex_txt 	dataobject.obj 
  