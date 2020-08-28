## Объект-склад
![](https://github.com/vectorcs1993/rave/blob/master/sprites/storage_steel_box.png) ![](https://github.com/vectorcs1993/rave/blob/master/sprites/storage_wood_box.png)
* **Наименование общее:** "Контейнер".
* **Различия по [[материалу|Item]]:** сталь, древесина.
* **Функции:** добавление, извлечение [[предметов|Item]], вычисление текущей и остаточной заполненности.
* **Класс родитель:** Wall.

Объект может хранить в себе [[предметы|Item]], для этого предусмотрены следующие характеристики: **список <ItemList> items** - хранилище [[предметов|Item]], <int> capacity - максимальная вместимость, <IntList> permission - разрешения для хранения, содержит в себе список id разрешенных для хранения [[предметов|Item]].

### Класс Storage
    class Storage extends Wall {
       ItemList items = new ItemList();
       int capacity;
       Storage (int id, int material, int x, int y, int direction) {
        super (id, material, x, y, direction);
        capacity = getCapacityDatabase();
       }
    public int getCapacity() {
    int capacity = 0;
    for (Item item : items) 
      capacity+=item.weight;
    return capacity;
    }
    private int getCapacityDatabase() {
    switch (material.id) {
    case Item.MAT_STEEL: 
      return 60;
    case Item.MAT_WOOD: 
      return 40;
    default: 
      return 10;
    }
    }
    public boolean isFreeCapacity() {
    if (getCapacity()<capacity) 
      return true;
    else
      return false;
    }
    public boolean isFreeCapacity(int count) {
    if (getCapacity()+count<=capacity) 
      return true;
    else
      return false;
    }

    public int getFreeCapacity() {
    return capacity-getCapacity();
    }
    public boolean add(Item item) {
    if (getCapacity()+item.weight<=capacity) {
      items.add(item);
      return true;
    } else 
    return false;
    }
    protected PImage getSpriteDatabase() {
    if (material!=null) {
      switch (material.id) {
      case Item.MAT_STEEL:
        return sprite_box_steel;
      case Item.MAT_WOOD:
        return sprite_box_wood;
      default:
        return none;
      }
    } 
    return none;
    }
    public void add(Item [] itemsList) {
    for (Item item : itemsList) 
      items.add(item);
    }
    private String getListNames() {
    if (items.isEmpty())
      return text_empty;
    else 
    return items.getNames();
    }
    protected String getDescript() {
    return super.getDescript()+
      text_capacity+": "+getCapacity()+"/"+capacity+"\n"+
      text_items+": "+getListNames()+"\n";
    }
    }
