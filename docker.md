### docker commands

| Command                           | Desc                                                   |
| --------------------------------- | ------------------------------------------------------ |
| docker build -t img_name .        | build image from path of dockerfile with specific name |
| docker rmi img_name               | remove image                                           |
| docker images                     | list all images                                        |
| docker ps -a                      | list all available containers                          |
| docker rm container_name          | remove container                                       |
| docker stop     container_name    | stop container                                         |
| docker exec -it container_name sh | take shell                                             |