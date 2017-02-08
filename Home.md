Welcome to the pyflat wiki!

Code to produce new wcs solutions for iPTF ctlgs:

import os
import pyfits as fit

from glob import glob
files=glob('*.ctlg')

for i in range(0,len(files)):
	print i,'/',len(files)-1
	os.system('solve-field '+files[i]+' --x-column X_IMAGE --y-column Y_IMAGE --sort-column FLUX_AUTO --width 2048 --height 4096')


	ctlg=fit.open(files[i])


	header=fit.open(files[i][:-4]+'wcs')[0].header
	#h_n=header[:50]

	header_old=ctlg[2].header
	#h_n=header_old[:61]+header_old[89:194]+header[:50]+header_old[290:]

	fit.append(files[i][:-5]+'new_ctlg.fits',data=ctlg[0].data,header=ctlg[0].header)
	fit.append(files[i][:-5]+'new_ctlg.fits',data=ctlg[1].data,header=ctlg[1].header)
	fit.append(files[i][:-5]+'new_ctlg.fits',data=ctlg[2].data,header=header)
	fit.append(files[i][:-5]+'new_ctlg.fits',data=ctlg[0].data,header=header_old)
	os.system('rm *.axy')
	os.system('rm *.corr')
	os.system('rm *-indx.xyls')
	os.system('rm *.match')
	os.system('rm *-objs.png')
	os.system('rm *.rdls')
	os.system('rm *.solved')


by setting some of the following options one can improve the speed:
        #os.system('solve-field '+name+'fits2 --downsample 2 -L 30 -H 60 -u amw --no-plots -S none -M none -R none -B none --axy none -N none -U none --overwrite --dir '+folder)
