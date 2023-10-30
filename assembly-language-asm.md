# transfernbytes of data from loc a to loc b
mov  r0,#30h       //source address 
mov  r1,#40h       //destination address 
mov  r7,#05h    //Number of bytes to be moved    
back: mov  a,@r0  
mov  @r1,a  
inc  r0  
inc  r1 
djnz  r7,back    //repeat till all data transferred  end