
val participantes = mutableListOf<String>()

val puntosParticipante = mutableListOf<MutableList<Int>>()

val categorias = arrayOf(
    "Leyenda",
    "Experto",
    "Competidor",
    "Novato"
)


fun main(){
    while(true){
        mostrarmenu()
        when(readln().toInt()){
            1 -> registarParticipantes()
            2 -> registarPuntos()
            3 -> consultarParticipante()
            4 -> mostrarEstadisticas()
            5 -> salir()

        }
    }
}


fun mostrarmenu(){
    println("""
        ===== TORNEO DE VIDEOJUEGOS =====
        
        1. Registrar participante
        2. Registrar puntos
        3. Consultar participante
        4. Mostrar estadísticas del torneo
        5. Salir
        
        Selecciona una opcion:
    """.trimIndent())
}



fun registarParticipantes(){
    println("INGRESA EL NOMBRE:")
    var nombre = readln()

    if (nombre.isEmpty()) {
        println("Invalido el nombre")
        return
    }

    if (existeParticipante(nombre)){
        println("Participante registrado")
        return
    }

    participantes.add(nombre)
    puntosParticipante.add(mutableListOf())
    println("Parcipante registrado")

}

fun existeParticipante(nombre: String): Boolean{
    return participantes.contains(nombre)
}


fun registarPuntos(){

    if (participantes.isEmpty()) {
        println("Participantes no registrados")
        return
    }

    println("LISTA DE PARTICIPANTES:")
    for(i in participantes){
        println(i)
    }

    println("INGRESA EL NOMBRE:")
    val nombre = readln()

    if(!existeParticipante(nombre)){
        println("Participante no registrado")
    }

    while(true){

        println("INGRESA LOS PUNTOS:")
        val puntos = readln().toInt()
        if (puntos <= 0){
            println("Los puntos deben de ser mayor a cero")
            continue
        }

        val index = participantes.indexOf(nombre)
        puntosParticipante[index].add(puntos)
        println("Puntos registrados")
        break
    }

}


fun consultarParticipante(){

    println("LISTA DE PARTICIPANTES:")
    for(i in participantes){
        println(i)
    }

    println("INGRESA EL NOMBRE:")
    val nombre = readln()

    if(!existeParticipante(nombre)){
        println("Participante no registrado")
    }

    val index = participantes.indexOf(nombre)
    val puntos = puntosParticipante[index]


    var totalPuntos = 0

    for(i in puntos){
        totalPuntos += i
    }

    val categoria = obtenerCategoria(totalPuntos)

    println("""
        ==== INFORMACION DEL PARTICIPANTE ====
        
        Nombre del participante: $nombre
        Total de puntos acumulados: $totalPuntos
        Categoría obtenida: $categoria
        
    """.trimIndent())
}


fun obtenerCategoria(puntos: Int): String{
    return when{
        puntos >= 1000 -> categorias[0]
        puntos >= 999 -> categorias[1]
        puntos >= 200 -> categorias[2]
        else -> categorias[3]
    }

}


fun mostrarEstadisticas(){
    if (participantes.isEmpty()) {
        println("No hay datos")
        return
    }

    var totalPuntos = 0

    var mayor = -1
    var menor = Int.MAX_VALUE

    var mejorParcipante= ""
    var peorParticipante = ""



    for (i in participantes.indices){
        var total = 0

        for (i in puntosParticipante[i]){
            total += i
            totalPuntos++
        }

        if (total > mayor){
            mayor = total
            mejorParcipante = participantes[i]
        }
        if (total < menor){
            menor = total
            peorParticipante = participantes[i]
        }


    }


    println("""
        
        ===== ESTADISTICAS DEL TORNEO =====

        Cantidad total de participantes ${participantes.size}
        Total de puntos acumulados en el torneo. $totalPuntos
        promedio de puntos por participante. $
        Participante con mayor cantidad de puntos. $mejorParcipante
        Participante con menor cantidad de puntos. $peorParticipante
        
    """.trimIndent())

}


fun salir() {
    print("¿Está seguro de salir? (S/N)")
    val opcion = readln()

    if (opcion == "S" || opcion == "s") {
        return
    }
}
