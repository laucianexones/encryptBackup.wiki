* encoding
* Serialization (cbor2) 
* bir yerde encrypt edip diğer tarafta şifre ile decrypt etme
* LZMA sıkıştırmayı (şifrelemeden önce olması gerekiyor) - parçalara bölme
> Serialize derken zaten düzgün bir şekilde dosyaya yazmayı kast ediyordum, Associated Data olarak dosyanın kaçıncı parça olduğunu ve tek tek checksum'ları yazmayı planlıyordum, böldükten sonra bir sorun olursa tamir etmesi kolay olsun diye.