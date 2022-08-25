## Configuración de Servidor SMTP
1. Ir a setting.py y definir una nueva sección al final de todo. Documentación de Email backends [[django](https://docs.djangoproject.com/en/4.1/topics/email/#email-backends)]
```python
# Emails
if DEBUG:
    EMAIL_BACKEND = "django.core.mail.backends.filebased.EmailBackend"
    EMAIL_FILE_PATH = BASE_DIR / 'sent:emails'
else:
    # Aqui hay que configurr un email real para producción
    pass
```
2. Copiar de el [git de django](https://docs.djangoproject.com/en/4.1/topics/email/#email-backends) los archivos:
* password_reset_complete.html
* password_reset_confirm.html
* password_reset_done.html
* password_reset_form.html

y ponerlos sobre nuestro fichero registration/templates/registration