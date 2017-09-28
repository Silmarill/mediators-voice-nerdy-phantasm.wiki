Идешь сюда

![](https://dl.dropboxusercontent.com/s/fstoqz9uj15d6op/shot_170917_133220.png)

Добавляешь свойство unity:scale

![](https://dl.dropboxusercontent.com/s/89cc24kkf86yk8y/shot_170917_133244.png)

в него указываешь число (1 / 16), где 16 - размер тайла. В данном случае это 0,0625
Т.е. если тайл - 256 то 0,00390625. Тогда 1 тайл будет равен одному метру в Unity3d.


используй слои 
![](https://dl.dropboxusercontent.com/s/czmv6mq8sddhr6f/shot_170917_133815.png)

Чтобы кодерам было проще работать со слоями в юнити добавляй им кастомное свойство **слоя **и **тага**: 

![](https://dl.dropboxusercontent.com/s/x6i33rzv14pun59/shot_170917_134007.png)

Чтобы с тайлами можно было взаимодействовать они должны быть с коллайдером.  В окне тайлов 

![](https://dl.dropboxusercontent.com/s/plyaa3cy29oebx3/shot_170917_134455.png)

спайки например имеют коллайдер со свойством "isTrigger" это позволяет превратить **твердый объект** в **область**. Т.е. можно будет обработать событие при попадании игрока в область со спайками. Игрок пройдет сквозь них (в отличии от блоков с землей, например), но отыграет какое-то событие. Для них надо указать свойство unity:isTrigger со значением true 

![](https://dl.dropboxusercontent.com/s/s2bpx1w7vv32vrn/shot_170917_135308.png)

потом качаешь это

http://www.seanba.com/tiled2unity

![](https://dl.dropboxusercontent.com/s/abhhk59r82tpytr/shot_170928_231922.png)