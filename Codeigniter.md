##  Error: undefined property load intelephense 1014 en codeigniter

```
Solucion: deshabilitar diagnostico en composer.json:  
	"suggest": {
		
		"intelephense.diagnostics.undefinedProperties": "false"
	},
```