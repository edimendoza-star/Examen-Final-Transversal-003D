
# Diccionario con lista
planes = {
    "F001": ["Plan basico", "Mensual", 1, False, False, False, "libre"],
    "F002": ["Plan full", "Mensual", 1, True, True, False,"libre"],
    "F003": ["Plan estudiante", "Trimestal", 3, False, True, "tarde"],
    "F004": ["Plan senior", "Trimestal", 3, True, False, "mañana"],
    "F005": ["Plan Anual Pro", "anual", 12, True, True, "libre"],
    "F006": ["Plan Nocturno", "Mensual", 1, False, True, "noche"],

}
#Cupos
inscripciones = {

    "F001": [14990, 30],
    "F002": [22990, 10],
    "F003": [39990, 0],
    "F004": [35990, 6],
    "F005": [159990, 2],
    "F006": [18990,15]

}

def menu():
    print("========= Menu princial ============")  
    print("1. Cupos por tipo de plan")
    print("2. Busqueda de planes por rango de precio")
    print("3. Actualizar precio de plan")
    print("4. Agregar plan")
    print("5. Eliminar")
    print("6. Salir")


# Definimos opcion
def LeerOpcion():
    try:
        opc = int(input("Ingresa la opcion"))
        if(opc >=1 and opc <= 6):
            return opc;
        else:
            raise ValueError;
    except ValueError:
        print("!Error debes de ingresar un numero mayor a 0 y que sea entero");

#Validamos el codigo no tenga nada
def ValidarCodigo(codigo):
    return(codigo.strip !="");


#Validamos que el nombre ingresado por el usuario no tenga espacios o nada osea vacio
def ValidarNombrePlan(nombre):
    return(nombre.strip !="");


# OPC 1 # Intente hacer con el .lower para que por ejemplo lo ingresado por el usuario sea igual que lo que se busca ej si el usuario lo ingresa en mayuscula hace que sea en miniscula y sea igual y pueda seguir
def CuposTipoDePlan(tipodeplan):
    tipodeplan =planes.lower()
    total_cupos = 0

for codigo, datos in planes.items():
    plan_planes = datos [0]
    if plan_planes.lower() == plan_planes.lower():
        print("")

     
    
#Intente buscar el precio utilizando for para recorrer la lista encontrar por la posocion elprecio
#OPC 2

def BusquedaPrecio(pmin, pmax):
    while True:
        try:

            pmin =int(input("Precio Min"))
            pmax =int(input("Precio Max"))
        except ValueError:
            print("Debe de ingresar numeros enteros")


            for codigo, datos in inscripciones.items():
                precio = datos [0]
                cantidad = datos [1]
                if precio >= pmin and precio <= pmax and cantidad > 0:
                    


 #OPC 3 intente actualiza el precio pero me da error
def actualizaCuposDispo (cupos):
    for i in range (len(planes)):
        if (cupos[i]["cupos"] >= 1):
            cupos [i]["cupos disponibles"] == True;

    
#OPC 5
def EliminarPlan(planes, inscripciones):
    codigo = input("Ingresa el codigo del plan que quieres borrar")
    posicion = BusquedaPrecio(planes, codigo)
    if posicion== -1:
        planes, inscripciones.pop(posicion)
        print("plan eliminado")
    else:
        print(f"!Error el {codigo} no se encuentra")
            
            
def programa():

    while True:
        menu()
        opc = LeerOpcion
        if opc == 1:
            plan= input("Ingresa el tipo de plan")
            CuposTipoDePlan(tipodeplan)
        
        elif opc == 2:
            pmin, pmax = BusquedaPrecio
            BusquedaPrecio(pmin, pmax)
            
        elif opc == 3:
            actualizaCuposDispo(planes,inscripciones)
        elif opc == 4:
            pass
        elif opc == 5:
            codigoeliminar = input("ingresa el codigo a eliminar")
            EliminarPlan(codigoeliminar)
        elif opc == 6:
            print("Gracias por utilizar el programa")
            break;



programa()

#OPC 4 No entendi muy bien como hacerla :(