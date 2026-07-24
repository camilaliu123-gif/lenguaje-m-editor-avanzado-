let
    // Paso 1: Fuente de datos original
    Origen = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("XZBBasMwEEWvIrSOy0i2WncZJ4GWNhAaly5MFoqihcDWGNmGXidn6BF8sY4VClF38z885v/fNFzwFX/X/Yg9OwRkQpHeYNdPozZu/vEkhQR4AKBLgiwyEBkoflo1XJK1x2mw7NXrdr525+AMkqmNsQMGh8MClf/gMsI5WbU1rb4g21szX/2NPXx87qo1Hc8q5YSMXBGfejdiYMUbCZOmLVQSVmaQR24ptp4o4NTqYAdW1dG4OLxVTCEBEXok63jcst33aIOneerqPqLIEyz/G+aJrC97NrpjL9vlzf0epUqZpdfpFw==", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [id_venta = _t, nombre_producto = _t, categoria = _t, precio = _t, fecha_venta = _t]),

    // Paso 2: Eliminar espacios al inicio y al final de nombre_producto
    LimpiarEspacios =
        Table.TransformColumns(
            Origen,
            {{"nombre_producto", Text.Trim, type text}}
        ),

    // Paso 3: Estandarizar la categoría
    EstandarizarCategoria =
        Table.TransformColumns(
            LimpiarEspacios,
            {{"categoria", Text.Proper, type text}}
        ),

    // Paso 4: Eliminar registros de prueba
    EliminarPruebas =
        Table.SelectRows(
            EstandarizarCategoria,
            each [categoria] <> "Prueba"
        ),

    // Paso 5: Asignar tipos de datos correctos
    TipoColumnas =
        Table.TransformColumnTypes(
            EliminarPruebas,
            {
                {"id_venta", Int64.Type},
                {"nombre_producto", type text},
                {"categoria", type text},
                {"precio", type number},
                {"fecha_venta", type date}
            }
        )

in
    TipoColumnas
