[[IBM backend]]

Project Achitecture
![[Pasted image 20260406131315.png]]


## excercise1-count-health-passing
```
============================================== test session starts ==============================================
platform linux -- Python 3.9.25, pytest-8.4.2, pluggy-1.6.0
rootdir: /home/project
plugins: Faker-37.12.0
collected 11 items / 9 deselected / 2 selected                                                                  

Back-End-Development-Pictures/tests/test_api.py ..                                                        [100%]

======================================== 2 passed, 9 deselected in 0.22s ========================================
(venv) theia:project$ 
```

## exercise2-get-pictures-passing
tests/test_api.py::test_health PASSED
tests/test_api.py::test_count PASSED
tests/test_api.py::test_data_contains_10_pictures PASSED
tests/test_api.py::test_get_picture PASSED
tests/test_api.py::test_get_pictures_check_content_type_equals_json PASSED

## Excercise 3
tests/test_api.py::test_health PASSED
tests/test_api.py::test_count PASSED
tests/test_api.py::test_data_contains_10_pictures PASSED
tests/test_api.py::test_get_picture PASSED
tests/test_api.py::test_get_pictures_check_content_type_equals_json PASSED
tests/test_api.py::test_get_picture_by_id PASSED
tests/test_api.py::test_pictures_json_is_not_empty PASSED

## exercise4-post-picture-passing
tests/test_api.py::test_health PASSED
tests/test_api.py::test_count PASSED
tests/test_api.py::test_data_contains_10_pictures PASSED
tests/test_api.py::test_get_picture PASSED
tests/test_api.py::test_get_pictures_check_content_type_equals_json PASSED
tests/test_api.py::test_get_picture_by_id PASSED
tests/test_api.py::test_pictures_json_is_not_empty PASSED
tests/test_api.py::test_post_picture PASSED
tests/test_api.py::test_post_picture_duplicate PASSED

## Exercise 5: Implement the PUT /picture endpoint

tests/test_api.py::test_health PASSED
tests/test_api.py::test_count PASSED
tests/test_api.py::test_data_contains_10_pictures PASSED
tests/test_api.py::test_get_picture PASSED
tests/test_api.py::test_get_pictures_check_content_type_equals_json PASSED
tests/test_api.py::test_get_picture_by_id PASSED
tests/test_api.py::test_pictures_json_is_not_empty PASSED
tests/test_api.py::test_post_picture PASSED
tests/test_api.py::test_post_picture_duplicate PASSED
tests/test_api.py::test_update_picture_by_id PASSED

## exercise6-delete-picture-passing

                                                                             

tests/test_api.py::test_health PASSED
tests/test_api.py::test_count PASSED
tests/test_api.py::test_data_contains_10_pictures PASSED
tests/test_api.py::test_get_picture PASSED
tests/test_api.py::test_get_pictures_check_content_type_equals_json PASSED
tests/test_api.py::test_get_picture_by_id PASSED
tests/test_api.py::test_pictures_json_is_not_empty PASSED
tests/test_api.py::test_post_picture PASSED
tests/test_api.py::test_post_picture_duplicate PASSED
tests/test_api.py::test_update_picture_by_id PASSED
tests/test_api.py::test_delete_picture_by_id PASSED

============================================== 11 passed in 0.07s ===============================================

### Back-End-Development-Songs


## songs-ex1-health-curl
(venv) kevin:Back-End-Development-Songs$ curl -X GET -i -w '\n' localhost:5000/health
HTTP/1.1 200 OK
Server: Werkzeug/2.1.2 Python/3.9.0
Date: Wed, 08 Apr 2026 16:02:53 GMT
Content-Type: application/json
Content-Length: 16
Connection: close

{"status":"OK"}


(venv) kevin:Back-End-Development-Songs$ curl -X GET -i -w '\n' localhost:5000/count
HTTP/1.1 200 OK
Server: Werkzeug/2.1.2 Python/3.9.0
Date: Wed, 08 Apr 2026 16:06:25 GMT
Content-Type: application/json
Content-Length: 13
Connection: close

{"count":20}

## songs-ex2-get-song-curl
(venv) kevin:Back-End-Development-Songs$ curl --request GET -i -w '\n' --url http://localhost:5000/song
HTTP/1.1 200 OK
Server: Werkzeug/2.1.2 Python/3.9.0
Date: Wed, 08 Apr 2026 16:16:17 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 6862
Connection: close

[{"_id": {"$oid": "69d67f4b2984e53616fbdd0b"}, "id": 1, "title": "duis faucibus accumsan odio curabitur convallis", "lyrics": "Morbi non lectus. Aliquam sit amet diam in magna bibendum imperdiet. Nullam orci pede, venenatis non, sodales sed, tincidunt eu, felis."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd0c"}, "id": 2, "title": "dictumst etiam faucibus cursus urna ut", "lyrics": "Suspendisse potenti. In eleifend quam a odio. In hac habitasse platea dictumst.\n\nMaecenas ut massa quis augue luctus tincidunt. Nulla mollis molestie lorem. Quisque ut erat."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd0d"}, "id": 3, "title": "in faucibus orci luctus et ultrices", "lyrics": "Integer tincidunt ante vel ipsum. Praesent blandit lacinia erat. Vestibulum sed magna at nunc commodo placerat.\n\nPraesent blandit. Nam nulla. Integer pede justo, lacinia eget, tincidunt eget, tempus vel, pede."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd0e"}, "id": 4, "title": "nulla quisque arcu libero rutrum ac", "lyrics": "Aliquam quis turpis eget elit sodales scelerisque. Mauris sit amet eros. Suspendisse accumsan tortor quis turpis.\n\nSed ante. Vivamus tortor. Duis mattis egestas metus."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd0f"}, "id": 5, "title": "luctus rutrum nulla tellus in sagittis dui vel nisl", "lyrics": "Duis consequat dui nec nisi volutpat eleifend. Donec ut dolor. Morbi vel lectus in quam fringilla rhoncus.\n\nMauris enim leo, rhoncus sed, vestibulum sit amet, cursus id, turpis. Integer aliquet, massa id lobortis convallis, tortor risus dapibus augue, vel accumsan tellus nisi eu orci. Mauris lacinia sapien quis libero.\n\nNullam sit amet turpis elementum ligula vehicula consequat. Morbi a ipsum. Integer a nibh."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd10"}, "id": 6, "title": "diam id ornare imperdiet sapien urna pretium nisl ut volutpat", "lyrics": "Quisque porta volutpat erat. Quisque erat eros, viverra eget, congue eget, semper rutrum, nulla. Nunc purus.\n\nPhasellus in felis. Donec semper sapien a libero. Nam dui."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd11"}, "id": 7, "title": "molestie sed justo pellentesque viverra pede ac", "lyrics": "Morbi non lectus. Aliquam sit amet diam in magna bibendum imperdiet. Nullam orci pede, venenatis non, sodales sed, tincidunt eu, felis.\n\nFusce posuere felis sed lacus. Morbi sem mauris, laoreet ut, rhoncus aliquet, pulvinar sed, nisl. Nunc rhoncus dui vel sem."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd12"}, "id": 8, "title": "adipiscing lorem vitae mattis nibh ligula nec sem duis aliquam", "lyrics": "Nam ultrices, libero non mattis pulvinar, nulla pede ullamcorper augue, a suscipit nulla elit ac nulla. Sed vel enim sit amet nunc viverra dapibus. Nulla suscipit ligula in lacus."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd13"}, "id": 9, "title": "ut rhoncus aliquet pulvinar sed nisl nunc rhoncus dui", "lyrics": "Phasellus in felis. Donec semper sapien a libero. Nam dui."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd14"}, "id": 10, "title": "lacinia nisi venenatis tristique fusce", "lyrics": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Proin risus. Praesent lectus.\n\nVestibulum quam sapien, varius ut, blandit non, interdum in, ante. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Duis faucibus accumsan odio. Curabitur convallis.\n\nDuis consequat dui nec nisi volutpat eleifend. Donec ut dolor. Morbi vel lectus in quam fringilla rhoncus."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd15"}, "id": 11, "title": "velit eu est congue elementum in", "lyrics": "In hac habitasse platea dictumst. Etiam faucibus cursus urna. Ut tellus.\n\nNulla ut erat id mauris vulputate elementum. Nullam varius. Nulla facilisi.\n\nCras non velit nec nisi vulputate nonummy. Maecenas tincidunt lacus at velit. Vivamus vel nulla eget eros elementum pellentesque."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd16"}, "id": 12, "title": "vestibulum vestibulum ante ipsum primis in faucibus orci luctus", "lyrics": "Proin leo odio, porttitor id, consequat in, consequat ut, nulla. Sed accumsan felis. Ut at dolor quis odio consequat varius.\n\nInteger ac leo. Pellentesque ultrices mattis odio. Donec vitae nisi."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd17"}, "id": 13, "title": "duis at velit eu est congue elementum in hac habitasse", "lyrics": "Morbi porttitor lorem id ligula. Suspendisse ornare consequat lectus. In est risus, auctor sed, tristique in, tempus sit amet, sem.\n\nFusce consequat. Nulla nisl. Nunc nisl.\n\nDuis bibendum, felis sed interdum venenatis, turpis enim blandit mi, in porttitor pede justo eu massa. Donec dapibus. Duis at velit eu est congue elementum."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd18"}, "id": 14, "title": "justo in blandit ultrices enim", "lyrics": "Phasellus sit amet erat. Nulla tempus. Vivamus in felis eu sapien cursus vestibulum.\n\nProin eu mi. Nulla ac enim. In tempor, turpis nec euismod scelerisque, quam turpis adipiscing lorem, vitae mattis nibh ligula nec sem.\n\nDuis aliquam convallis nunc. Proin at turpis a pede posuere nonummy. Integer non velit."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd19"}, "id": 15, "title": "eget tempus vel pede morbi porttitor lorem", "lyrics": "Suspendisse potenti. In eleifend quam a odio. In hac habitasse platea dictumst.\n\nMaecenas ut massa quis augue luctus tincidunt. Nulla mollis molestie lorem. Quisque ut erat.\n\nCurabitur gravida nisi at nibh. In hac habitasse platea dictumst. Aliquam augue quam, sollicitudin vitae, consectetuer eget, rutrum at, lorem."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd1a"}, "id": 16, "title": "interdum mauris non ligula pellentesque", "lyrics": "Sed sagittis. Nam congue, risus semper porta volutpat, quam pede lobortis ligula, sit amet eleifend pede libero quis orci. Nullam molestie nibh in lectus."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd1b"}, "id": 17, "title": "at velit vivamus vel nulla eget eros elementum pellentesque", "lyrics": "Aliquam quis turpis eget elit sodales scelerisque. Mauris sit amet eros. Suspendisse accumsan tortor quis turpis."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd1c"}, "id": 18, "title": "dapibus dolor vel est donec odio", "lyrics": "Vestibulum ac est lacinia nisi venenatis tristique. Fusce congue, diam id ornare imperdiet, sapien urna pretium nisl, ut volutpat sapien arcu sed augue. Aliquam erat volutpat."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd1d"}, "id": 19, "title": "eget eros elementum pellentesque quisque porta", "lyrics": "Aliquam quis turpis eget elit sodales scelerisque. Mauris sit amet eros. Suspendisse accumsan tortor quis turpis."}, {"_id": {"$oid": "69d67f4b2984e53616fbdd1e"}, "id": 20, "title": "vitae consectetuer eget rutrum at lorem integer tincidunt", "lyrics": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Proin risus. Praesent lectus."}]


## songs-ex5-put-song-passing
(venv) kevin:Back-End-Development-Songs$ curl --request PUT \
  -i -w '\n' \
  --url http://localhost:5000/song/1 \
  --header 'Content-Type: application/json' \
  --data '{
                "lyrics": "yay hey yay yay",
                "title": "yay song"
    }'
HTTP/1.1 201 CREATED
Server: Werkzeug/2.1.2 Python/3.9.0
Date: Wed, 08 Apr 2026 17:24:42 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 104
Connection: close

{"_id": {"$oid": "69d68f463f5198e282aece5c"}, "id": 1, "title": "yay song", "lyrics": "yay hey yay yay"}


## songs-ex6-delete-song-passing
(venv) kevin:Back-End-Development-Songs$ curl --request DELETE   -i -w '\n'   --url http://localhost:5000/song/14   --header 'Content-Type: "application/json"'
HTTP/1.1 204 NO CONTENT
Server: Werkzeug/2.1.2 Python/3.9.0
Date: Wed, 08 Apr 2026 17:31:11 GMT
Content-Type: application/json
Connection: close


## Back-end-Development-Capstone readme URL
https://github.com/KevinEstebanQ/Back-end-Development-Capstone/blob/main/README.md

## django-migrate
(venv) theia:Back-end-Development-Capstone$ python manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, concert, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying auth.0012_alter_user_first_name_max_length... OK
  Applying concert.0001_initial... OK
  Applying sessions.0001_initial... OK
## django-app-browser.jpg
![[Pasted image 20260409110530.png]]

## django-song-modal.jpg
![[Pasted image 20260409111303.png]]

## django-photos.jpg

![[Pasted image 20260409111448.png]]

## deploy-getpic-1
![[Pasted image 20260409133127.png]]
## deploy-getpic-2
![[Pasted image 20260409133851.png]]


## deploy-getson-1
![[Pasted image 20260409134315.png]]


## deploy-getsong-2
![[Pasted image 20260409134354.png]]

## deploy-getsons-3
![[Pasted image 20260409135333.png]]

## deploy-getsong-4
![[Pasted image 20260409135803.png]]

## deploy-getsong-5
![[Pasted image 20260409140153.png]]

## django-songs-photos-migrate
![[Pasted image 20260409141304.png]]

## deploy-getdjango-1
![[Pasted image 20260409142034.png]]
## deploy-getdjango-3
(venv) theia:Back-end-Development-Capstone$ kubectl apply -f ./deployment.yml
Warning: resource deployments/djangoserver is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by kubectl apply. kubectl apply should only be used on resources created declaratively by either kubectl create --save-config or kubectl apply. The missing annotation will be patched automatically.
deployment.apps/djangoserver configured
## deploy-getdjango-4

![[Pasted image 20260409144341.png]]

## deploy-getdjango-5
![[Pasted image 20260409144405.png]]

## deploy-getdjango-6
![[Pasted image 20260409144420.png]]

## deploy-getdjango-7
![[Pasted image 20260409144520.png]]
## deploy-getdjango-8
![[Pasted image 20260409144546.png]]