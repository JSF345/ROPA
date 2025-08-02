from abc import ABC, abstractmethod
# se utiliza clase abstracta
# Clase abstracta Producto
class Producto(ABC):
    def __init__(self, nombre, precio, stock):
        self.nombre = nombre
        self.precio = precio
        self.stock = stock

    @abstractmethod
    def mostrar_detalles(self):
        pass

    def actualizar_stock(self, cantidad):
        self.stock += cantidad
        print(f"Stock actualizado: {self.stock} unidades de {self.nombre}")

# Subclase Camiseta
class Camiseta(Producto):
    def __init__(self, nombre, precio, stock, talla, tipo_manga):
        super().__init__(nombre, precio, stock)
        self.talla = talla
        self.tipo_manga = tipo_manga

    def mostrar_detalles(self):
        print(f"Camiseta: {self.nombre}, Precio: ${self.precio}, Stock: {self.stock}, Talla: {self.talla}, Manga: {self.tipo_manga}")

# Subclase Pantalon
class Pantalon(Producto):
    def __init__(self, nombre, precio, stock, talla, tipo_corte):
        super().__init__(nombre, precio, stock)
        self.talla = talla
        self.tipo_corte = tipo_corte

    def mostrar_detalles(self):
        print(f"Pantalón: {self.nombre}, Precio: ${self.precio}, Stock: {self.stock}, Talla: {self.talla}, Corte: {self.tipo_corte}")

# Subclase Vestido
class Vestido(Producto):
    def __init__(self, nombre, precio, stock, talla, largo):
        super().__init__(nombre, precio, stock)
        self.talla = talla
        self.largo = largo

    def mostrar_detalles(self):
        print(f"Vestido: {self.nombre}, Precio: ${self.precio}, Stock: {self.stock}, Talla: {self.talla}, Largo: {self.largo}")

# Gestión de inventario
inventario = [
    Camiseta("Camiseta básica", 300.00, 10, "M", "Corta"),
    Pantalon("Jeans ajustados", 1000.00, 5, "32", "Slim"),
    Vestido("Vestido de verano", 1200.00, 3, "S", "Corto")
]

# Demostramos  polimorfismo
for producto in inventario:
    producto.mostrar_detalles()
    producto.actualizar_stock(2)
