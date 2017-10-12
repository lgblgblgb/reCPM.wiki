FCB is 33 bytes long structure, however - it seems - some functions requires even 36 bytes.

FCB+00h DR - Drive code: 0 = default drive for file, 1-16 = A:-P: (In DOSPLUS, bit 7 can be 1 to signal the op is related to directories and not plain files)
           
FCB+01h Fn - Filename, 7-bit ASCII, with uppercase. Bit#7 of each files (often called F1'-F8') have special meaning and only the lower 7 bits used for the filename: F1'-F4' user defined attributes. F5'-F8' interface attributes (to change the behaviour of some BDOS functions or hinting error conditions?)


FCB+09h Tn - File type ie "extension", 7-bit ASCII, like with filename. Here top bits are T1'-T3': T1'=read-only, T2'=system/hidden, T3'=archive bit

FCB+0Ch EX - Current extent number, should be initialized to zero by caller (but 0-31 later during I/O ops)

FCB+0Dh S1 - Reserved ... some other resources use the term "CS" for this byte with meaning of checksum of an (open) FCB.

FCB+0Eh S2 - Reserved ... some other resources refers it with name "RS" (maybe for "reserved")

FCB+0Fh RC - Maybe (?) should set to zero on opening file. Record count for extent (values >128 means 128???)

FCB+10h-1Fh AL - Some other resources names these fields as D0-D15. Contains the second half of the directory entry, or other internal usage. Also used in case of rename operation.

FCB+20h CR - Current record within an extent in case of sequential write/read ops. Usually set to zero by the caller.

FCB+21h R0,R1,R2 - Random access record number in CP/M 2, a 16-bit value, where R2 is only used for overflow, but true 18 bit value in CP/M v3.

Notes:

* Some CP/M programs manipulates FCB directly to "save" some CP/M calls ... for example EX, RC, S2, CR should be set to zero, to seek to offset 0 ("file pointer rewind").
* It seems the most canonical way to interpret: S2 = extent high byte, ie number of the 512K "slice", EX = current extent, ie the number of 16K sized "slice" within the current 512K sized "slice", CR = current record, ie the number of 128 bytes sized record within the current 16K sized "slice"
* BDOS should update FCB even on file read/write ops eg reflecting current file pos, whatever
