ARG version
FROM almalinux:${version:-9}
# FROM almalinux:9
ARG course=devops\
    trainer=siva \
    duration=3months
ENV course=$course \
    trainer=$trainer \
    duration=$duration
RUN echo "Course Name: $course, Trainer Name: $trainer, Duration: $duration , Version: $version"
#RUN echo "Course Name: $course, Trainer Name: $trainer, Duration: $duration "
CMD ["sleep","300"]