# ESTATICA
## "TERRITORIO_ESTATICO"
Este tipo de alcance, llevaria por nombre "territorio_estatico", y dentro de este sus variables serian accesibles desde cualquier parte del códgio, todo mediante las referencias de pandillas como en el juego de GTA.

### EJEMPLO
function contar_atracos() {
    territorio_estatico $contador = 0;
    $contador++;
    echo "Esta función ha sido llamada $contador veces.";
}                          

# LOCAL
## "TERRITORIO_LOCAL"
En GTA, se nos llegan a presentar varias pandillas, cada una con un territorio en especifico. Es por eso que este tipo de alcance, llevaria por nombre "territorio_local", y dentro de este sus variables serian accesibles unicamente dentro de una función. 

### EJEMPLO
function mostrar_local() {
    $territorio_local_variable = "Soy el pandillero local";
    echo $local_variable;
}   

# GLOBAL
## "TERRITORIO_GLOBAL"
En GTA, se nos llegan a presentar varias pandillas, cada una con un territorio en especifico, algunos más grandes que otros. Es por eso que este tipo de alcance, llevaria por nombre "territorio_global", y dentro de este sus variables serian accesibles desde cualquier parte del código, 

### EJEMPLO
$territorio_global_variable = "Soy una pandilla de renombre";

function mostrar_global() {
    global $global_variable;
    echo $global_variable;
}

# SUPERGLOBAL
## "TERRITORIO_SUPERGLOBAL"
En GTA, se nos llegan a presentar varias pandillas, cada una con un territorio en especifico, algunos más grandes que otros. Es por eso que este tipo de alcance, llevaria por nombre "territorio_superglobal", y dentro de este sus variables serian accesibles desde cualquier parte del código, 

### EJEMPLO
$_territorio_superglobal['player_name']


![](https://wallpapercave.com/wp/wp1809637.jpg)
