# Прием изображения из RAW data файла
```
if true
  % row=1024;  col=1024;
fin=fopen('b1.raw','r');
I=fread(fin,row*col,'uint8=>uint8'); 
Z=reshape(I,row,col);
Z=Z';
k=imshow(Z)
end
```