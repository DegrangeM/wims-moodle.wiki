### Étapes

- Ouvrir le fichier `answer.phtml`

- Chercher la ligne `!ifval $module_score>9.8`

- Ajouter avant : 

```html
  <script type="text/javascript">
    window.parent.postMessage({ action: 'wims::result', score: $module_score }, '*');
  </script>
```

- Sauvegardez le fichier modifié. N'hésitez pas à ajouter votre serveur sur la [liste des serveurs compatibles
](https://github.com/DegrangeM/wims-moodle/wiki/Liste-des-serveurs-compatibles)

### Résumé de la modification

```diff
 <br class="spacer clearall" />
 !if $status=$empty
   <span class="oef_modulescore">
     !if $qnum>1
       $name_serie_score
     !else
       $name_exo_score
     !endif
   </span>
+  <script type="text/javascript">
+    window.parent.postMessage({ action: 'wims::result', score: $module_score }, '*');
+  </script>
   !ifval $module_score>9.8
     <span class="oef_congratulations">$wims_name_Congratulations</span>
   !endif
   !if $toolate!=$empty and $score>$module_score
     <span class="oef_penalty">$name_penalty</span>
   !endif
 !endif
 !!end of .content
```