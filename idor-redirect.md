# Idor Leakage In Redirect

## Scenario

Developer melakukan redirect disaat user lain mencoba mengganti parameter dengan object tertentu dan dialihkan ke halaman login sebagai redirect

## Problem

walaupun dilakukan redirect tenyata developer melakukan kesalahan dengan manaruh data sensitive dari pergantian paramater sesuai object dibawah redirect /login dan dapat dibaca melalui burp suite 

## Impact 
Jika burp suite menangkap render sebelum redirect
- attacker dapat mendapat hak akses ke object reference

