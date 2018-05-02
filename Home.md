Welcome to the my_web wiki!
from __future__ import unicode_literals

from django.db import models

# Create your models here.
class Plan(models.Model):
	
	text = models.CharField(max_length=200)
	date_added = models.DateTimeField(auto_now_add=True)
	 
	def __str__(self):
		return self.text
		
class Entry(models.Model):
	plan = models.ForeignKey(Plan)
	text = models.TextField()
	date_added = models.DateTimeField(auto_now_add=True)
	
	class Meta:
		verbose_name_plural = 'entries'
		
	def __str__(self):
		
		return self.text[:50]+"..."	
	
			
