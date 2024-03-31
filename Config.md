
### player.show_toast
whether or not the toast should appear when a player got killed  
&#45; type: boolean  
&#45; default: true  

### player.timeout
time in ms after which the toast disappears  
&#45; type: integer  
&#45; default: 2000  
&#45; min-value: 250  
&#45; max-value: 20000  

### player.theme (since v1.1.0)
which style of toast should be used  
&#45; type: string  
&#45; default: `ADVANCEMENT`  
&#45; options: `ADVANCEMENT`, `REIPCE`, `TUTORIAL` ([see previews here](#Themes))  


### player.first_line
what text to display in the first line of the toast  
&#45; type: string  
&#45; default: `KILLED`  
&#45; options: `KILLED`, `KILLED_DISTANCE`, `DISTANCE`, `ENTITY_TYPE`  

### player.second_line
what text to display in the second line of the toast  
&#45; type: string  
&#45; default: `KILLED`  
&#45; options: `KILLED`, `KILLED_DISTANCE`, `DISTANCE`, `ENTITY_TYPE`, `NONE`  

---

### entity.show_toast
whether or not the toast should appear when a entity got killed  
&#45; type: string  
&#45; default: `NOT_EXCLUDED`  
&#45; options:
  - `ALL` (show toast for all mobs),  
  - `ONLY_NAMED` (show toast only for mobs with special names)  
  - `NOT_EXCLUDED` (show toast for all mobs that are not excluded)  
  - `NONE` (toasts for mobs disabled)  

### entity.timeout
time in ms after which the toast disappears  
&#45; type: integer  
&#45; default: 2000  
&#45; min-value: 250  
&#45; max-value: 20000  

### entity.theme (since v1.1.0)
which style of toast should be used  
&#45; type: string  
&#45; default: `ADVANCEMENT`  
&#45; options: `ADVANCEMENT`, `REIPCE`, `TUTORIAL` ([see previews here](#Themes))  


### entity.first_line
what text to display in the first line of the toast  
&#45; type: string  
&#45; default: `KILLED_DISTANCE`  
&#45; options: `KILLED`, `KILLED_DISTANCE`, `DISTANCE`, `ENTITY_TYPE`  

### entity.second_line
what text to display in the second line of the toast  
&#45; type: string  
&#45; default: `ENTITY_TYPE`  
&#45; options: `KILLED`, `KILLED_DISTANCE`, `DISTANCE`, `ENTITY_TYPE`, `NONE`  

### entity.excludes
all mobs in here will not trigger a toast when killed  
&#45; type: list of entity types  
&#45; default: list of entity types    

---

### Default Config
```json
{
	"player": {
		"show_toast": true,
		"timeout": 2000,
                "theme": "ADVANCEMENT",
		"first_line": "KILLED",
		"second_line": "DISTANCE"
	},
	"entity": {
		"show_toast": "NOT_EXCLUDED",
		"timeout": 5000,
                "theme": "ADVANCEMENT",
		"first_line": "KILLED_DISTANCE",
		"second_line": "ENTITY_TYPE",
		"excludes": [
			"minecraft:bat"
		]
	}
}
```
---

### Themes
example images of the possible themes

#### ADVANCEMENT
<img src="https://i.ibb.co/fGTXPQ4/theme-advancement.png" alt="theme-advancement" border="0">  

#### RECIPE
<img src="https://i.ibb.co/PQ79D13/theme-recipe.png" alt="theme-recipe" border="0">  

#### TUTORIAL
<img src="https://i.ibb.co/jRRjDcD/theme-tutorial.png" alt="theme-tutorial" border="0">
