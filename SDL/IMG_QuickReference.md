--------------- Generic --------------------

IMG_INIT(flags) : Initialize SDL_image and load support for formats (IMG_INIT_JPG|IMG_INIT_PNG|IMG_INIT_TIF)
	TBH, I've always preferred png since they're lossless & compact
	It returns "flags" that were successfully loaded; so, if ret_flags != flags, one/all of the image format loading failed

IMG_Load(<path-) : same as SDL_LoadBMP(), returns SDL_Surface

 
