# Welcome to the salsa-ts wiki!

Salsa-ts is an web application developed for analyzing the observational data from the [SALSA Onsala radio telescope](https://liv.oso.chalmers.se/salsa/). This document will describe how to use the tool. To use it, please visit [https://appolloford.github.io/salsa-ts/](https://appolloford.github.io/salsa-ts/).

## Introduction

[SALSA](https://liv.oso.chalmers.se/salsa/) is a collection of a few small (2.3m) radio telescopes situated at [Onsala Space Observatory](http://www.chalmers.se/oso) in Sweden. The telescopes are open to everyone to do observations. As many other observational data, the telescopes export the data in FITS format. A popular way to read these files is utilizing the [Astropy](https://www.astropy.org/) package. However, this may not be friendly for the users without programming experience. Therefore, it is important to have a graphic user interface to help users read and analyze the observational results.

There was two tools developed before:
> - Salsa-J: a software package that is used to reduce spectral data from the SALSA telescopes, but can also be used as a simple image editor and processor. A spectral module with functionality to reduce SALSA data is available. The main advantage of SalsaJ is its easy- to-use point-and-click interface. The main disadvantage is that reducing many spectra can be tedious. SalsaJ can be downloaded at the SALSA website. SalsaJ was developed for the European Hands-On Universe (EU-HOU) project, an education project aimed to provide interesting exercises in the field of astronomy for high school students.
> - SalsaSpectrum is a data reduction environment written in the popular mathematical soft- ware Matlab - aimed for reduction of data from SALSA Onsala, developed by Daniel Dahlin.

However, these tools rely on Java and MATLAB, and have trouble to distribute. Salsa-ts is then developed as a web application and deployed on Github pages to make sure users can access the website from anywhere.

In the following section, we will describe how the functions provide by the tool.

## Quickstart

In this section, we will have a quick tutorial to reproduce the following image.

[[/images/quickstart.png|An example of salsa-ts analysis]]

## Usage

TBD

### Upload data

TBD

### Zoom

TBD

### Baseline fitting

TBD

#### Select baseline points

TBD

#### Fit baseline and subtraction

TBD

#### Clean results

TBD

## Development
